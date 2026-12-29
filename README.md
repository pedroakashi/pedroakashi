import json
import os
import urllib.parse

import boto3
from boto3.s3.transfer import TransferConfig

HUBBLE_ROLE_ARN = os.environ["HUBBLE_ROLE_ARN"]          # role criada na Conta Hubble
SFG_BUCKET_RECEIVE = os.environ["SFG_BUCKET_RECEIVE"]    # b2b-receive-<amb>
SFG_PREFIX = os.environ["SFG_PREFIX"]                    # SUA-SIGLA
BUCKET_ENTRADA = os.environ["BUCKET_ENTRADA"]            # sua-sigla-sftp-entrada-<amb>
TRANSFORMADORA = os.environ.get("TRANSFORMADORA_FUNCTION", "").strip()  

sts = boto3.client("sts")
ls3 = boto3.client("s3")          # S3 da nossa conta
lambda_client = boto3.client("lambda")

# cópia em partes (multipart) para arquivos grandes
transfer_config = TransferConfig(
    multipart_threshold=64 * 1024 * 1024,
    multipart_chunksize=64 * 1024 * 1024,
    max_concurrency=10,
)


def cliente_s3_hubble():
    
    login = sts.assume_role(
        RoleArn=HUBBLE_ROLE_ARN,
        RoleSessionName="captura_sftp_lambda",
    )
    cred = login["Credentials"]
    return boto3.client(
        "s3",
        aws_access_key_id=cred["AccessKeyId"],
        aws_secret_access_key=cred["SecretAccessKey"],
        aws_session_token=cred["SessionToken"],
    )


def extrair_arquivos(record):
   
    body = json.loads(record["body"])

    if body.get("Type") == "Notification" and "Message" in body:
        body = json.loads(body["Message"])

    if body.get("Event") == "s3:TestEvent":
        print("[INFO] s3:TestEvent recebido - ignorando")
        return []

    arquivos = []
    for r in body.get("Records", []):
        if "s3" in r:
            bucket = r["s3"]["bucket"]["name"]
            key = urllib.parse.unquote_plus(r["s3"]["object"]["key"])
            arquivos.append((bucket, key))

    if not arquivos:
        raise ValueError("Formato de mensagem não reconhecido: " + json.dumps(body)[:2000])

    return arquivos


def copiar_para_entrada(rs3, bucket, key):
  
    response = rs3.get_object(Bucket=bucket, Key=key)
    print("[INFO] recebendo arquivo '{0}' modificado em {1} ({2} bytes)".format(
        key, response["LastModified"], response["ContentLength"]))

    ls3.upload_fileobj(
        Fileobj=response["Body"],
        Bucket=BUCKET_ENTRADA,
        Key=key,
        Config=transfer_config,
    )
    
    return response.get("Metadata", {})


def chamar_transformadora(key, metadata):
    """Invoca a transformadora de forma SÍNCRONA (RequestResponse)."""
    resp = lambda_client.invoke(
        FunctionName=TRANSFORMADORA,
        InvocationType="RequestResponse",
        Payload=json.dumps({"bucket": BUCKET_ENTRADA, "key": key, "metadata": metadata}),
    )
    payload = json.loads(resp["Payload"].read() or "{}")
    if resp.get("FunctionError"):
        raise RuntimeError("Transformadora falhou: {0}".format(payload))
    print("[INFO] transformadora OK: {0}".format(payload))


def listar_hubble(rs3, prefixo=None):
    
    prefixo = prefixo or (SFG_PREFIX + "/")
    resultado = {"bucket": SFG_BUCKET_RECEIVE, "prefixo_consultado": prefixo}

    # pastas no primeiro nível do bucket (mostra se é MX3/ ou mx3/)
    try:
        resp = rs3.list_objects_v2(Bucket=SFG_BUCKET_RECEIVE, Delimiter="/", MaxKeys=100)
        resultado["pastas_na_raiz"] = [p["Prefix"] for p in resp.get("CommonPrefixes", [])]
    except Exception as e:
        resultado["pastas_na_raiz"] = "erro: {0}".format(e)

    # arquivos dentro do prefixo da sigla
    try:
        resp = rs3.list_objects_v2(Bucket=SFG_BUCKET_RECEIVE, Prefix=prefixo, MaxKeys=50)
        arquivos = [
            {"key": o["Key"], "tamanho_bytes": o["Size"], "modificado": str(o["LastModified"])}
            for o in resp.get("Contents", [])
        ]
        resultado["quantidade_arquivos"] = len(arquivos)
        resultado["arquivos"] = arquivos
    except Exception as e:
        resultado["arquivos"] = "erro: {0}".format(e)

    print("[INFO] listagem: " + json.dumps(resultado, ensure_ascii=False))
    return resultado


def lambda_handler(event, context):
    rs3 = cliente_s3_hubble()

    if event.get("acao") == "listar":
        return listar_hubble(rs3, event.get("prefixo"))
    falhas = []

    for record in event.get("Records", []):
        try:
            for bucket, key in extrair_arquivos(record):
                if bucket != SFG_BUCKET_RECEIVE:
                    print("[WARN] bucket inesperado '{0}' - ignorando".format(bucket))
                    continue
                if not key.startswith(SFG_PREFIX + "/") or key.endswith("/"):
                    print("[WARN] key fora da pasta da sigla ou é pasta: '{0}' - ignorando".format(key))
                    continue

                metadata = copiar_para_entrada(rs3, bucket, key)
                print("[INFO] arquivo copiado para s3://{0}/{1}".format(BUCKET_ENTRADA, key))

                if TRANSFORMADORA:
                    chamar_transformadora(key, metadata)
                else:
                    print("[INFO] TRANSFORMADORA_FUNCTION vazia - transformadora nao chamada (fase 1)")

        except Exception as e:
            print("[ERROR] mensagem {0}: {1}".format(record.get("messageId"), e))
            falhas.append({"itemIdentifier": record["messageId"]})


    return {"batchItemFailures": falhas}
