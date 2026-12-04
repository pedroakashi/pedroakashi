
powershell -Command "[System.Net.WebRequest]::GetSystemWebProxy().GetProxy('https://sqs.sa-east-1.amazonaws.com').AbsoluteUri"







r"""
Teste da SQS de curvas com a FILA DE VERDADE (AWS dev), rodando as duas Lambdas na sua máquina:

  1. publica as mensagens da captura na fila, com o sqs_service.py da Lambda de captura
  2. lê as mensagens da fila (como o gatilho SQS faria)
  3. passa para o lambda_handler da Lambda de gravação (pasta ..\gravardadosmurex) no formato do gatilho
  4. apaga da fila só as mensagens que deram certo (igual ao ReportBatchItemFailures);
     as com erro ficam na fila e, depois de 3 tentativas, vão para a DLQ
  5. (opcional) repete as com erro na hora, sem esperar os 600 s, para ver a mensagem chegar na DLQ

  python teste_sqs.py

Antes de rodar:
  - a fila precisa existir (criada pelo console ou pela esteira) e você precisa da URL dela;
  - credenciais temporárias da AWS no terminal: no portal de acesso da AWS, conta dev, "Chaves de acesso"
    -> "Opção 1: definir variáveis de ambiente" -> aba PowerShell -> copiar e colar no terminal do VS Code
    (vale algumas horas; não salve essas chaves em arquivo nem mande em chat);
  - boto3 instalado (pip install boto3).

Mensagens usadas (a primeira que existir):
  respostas_reais\mensagens_sqs_real.json   (teste_real.py: dado real, ex.: BRL_BRm0)
  mensagens_sqs.json                        (teste_local.py: dado simulado)
"""
import json
import os
import subprocess
import sys

PASTA = os.path.dirname(os.path.abspath(__file__))
PASTA_GRAVACAO = os.path.join(os.path.dirname(PASTA), "gravardadosmurex")
SAIDA = os.path.join(PASTA, "respostas_reais")
REGIAO = os.getenv("AWS_REGION_NAME", "sa-east-1")
FILA_PADRAO = "https://sqs.sa-east-1.amazonaws.com/338890946726/murex-curves-queue-dev"
sys.path.insert(0, PASTA)
os.environ.setdefault("LOG_JSON", "false")


def _perguntar(texto, padrao=""):
    resposta = input(f"{texto}" + (f" [{padrao}]" if padrao else "") + ": ").strip()
    return resposta or padrao


def _arquivo_mensagens():
    for caminho in (os.path.join(SAIDA, "mensagens_sqs_real.json"), os.path.join(PASTA, "mensagens_sqs.json")):
        if os.path.exists(caminho):
            return caminho
    return None


def main():
    print("=" * 90)
    print("TESTE DA SQS DE CURVAS (fila real na AWS + Lambdas locais)")
    print("=" * 90)
    try:
        import boto3
    except ImportError:
        print("boto3 não está instalado: rode  pip install boto3  (ou faça o teste pelo console da AWS).")
        return

    _configurar_rede(boto3)
    sts_ok = _checar_credencial(boto3)
    if sts_ok is False:
        return

    url_fila = _perguntar("URL da fila", os.getenv("FILA_CURVAS_URL") or FILA_PADRAO)
    arq = _perguntar("Arquivo de mensagens", _arquivo_mensagens() or "")
    if not arq or not os.path.exists(arq):
        print("Nenhum arquivo de mensagens. Rode antes o teste_real.py (ex.: curva BRL_BRm0) ou o teste_local.py.")
        return
    with open(arq, encoding="utf-8") as f:
        mensagens = json.load(f)
    leves = any(m.get("pk") for m in mensagens)
    print(f"{len(mensagens)} mensagem(ns) de {arq} ({'com chaves do DynamoDB' if leves else 'completas'})")

    sqs = boto3.client("sqs", region_name=REGIAO)
    try:
        atributos = sqs.get_queue_attributes(QueueUrl=url_fila, AttributeNames=["All"])["Attributes"]
    except Exception as e:
        tipo = _tipo_erro(e)
        print(f"Não consegui acessar a fila: {type(e).__name__}: {str(e)[:200]}")
        if tipo == "rede":
            _ajuda_rede()
        elif tipo == "ssl":
            _ajuda_ssl()
        elif tipo == "credencial":
            _ajuda_credencial()
        elif "AccessDenied" in str(e) or "NonExistentQueue" in str(e):
            print("-> Credencial OK, mas sem permissão nessa fila ou a URL está errada. Confira a URL; permissão: Well.")
        return
    print(f"Fila OK: visibilidade {atributos.get('VisibilityTimeout')} s, "
          f"DLQ: {json.loads(atributos['RedrivePolicy'])['deadLetterTargetArn'].split(':')[-1] if 'RedrivePolicy' in atributos else 'não configurada'}")

    # 1) publicar com o código da Lambda de captura
    os.environ["FILA_CURVAS_URL"] = url_fila
    os.environ["AWS_REGION_NAME"] = REGIAO
    from sqs_service import publicar_mensagem
    for m in mensagens:
        publicar_mensagem(m)
    print(f"\n[1] {len(mensagens)} mensagem(ns) publicada(s) na fila pelo sqs_service.py")

    # 2) ler da fila (como o gatilho SQS)
    recebidas, tentativas = [], 0
    while len(recebidas) < len(mensagens) and tentativas < 5:
        tentativas += 1
        lote = sqs.receive_message(QueueUrl=url_fila, MaxNumberOfMessages=10, WaitTimeSeconds=5,
                                   AttributeNames=["All"], MessageAttributeNames=["All"]).get("Messages", [])
        recebidas += lote
    print(f"[2] {len(recebidas)} mensagem(ns) lida(s) da fila")
    if not recebidas:
        print("Nenhuma mensagem voltou. Confira a URL e se a fila não tem outro consumidor (gatilho) ligado.")
        return
    for m in recebidas[:3]:
        attrs = {k: v.get("StringValue") for k, v in (m.get("MessageAttributes") or {}).items()}
        print(f"    id {m['MessageId'][:8]}...  tentativa {m['Attributes'].get('ApproximateReceiveCount')}  atributos {attrs}")

    falhas = _gravar_e_apagar(sqs, url_fila, recebidas, arq, leves)
    if falhas is None:
        return

    # 5) opcional: repetir as que falharam na hora (sem esperar a visibilidade) até caírem na DLQ
    max_tentativas = int(json.loads(atributos["RedrivePolicy"])["maxReceiveCount"]) if "RedrivePolicy" in atributos else 0
    if falhas and max_tentativas and _perguntar(
            f"\nRepetir as {len(falhas)} com erro agora até irem para a DLQ ({max_tentativas} tentativas)? s/N", "N").lower() == "s":
        pendentes = [m for m in recebidas if m["MessageId"] in falhas]
        for rodada in range(2, max_tentativas + 2):
            for m in pendentes:                         # volta a ficar visível já (no gatilho real: após 600 s)
                sqs.change_message_visibility(QueueUrl=url_fila, ReceiptHandle=m["ReceiptHandle"], VisibilityTimeout=0)
            novas = []
            for _ in range(3):
                novas += sqs.receive_message(QueueUrl=url_fila, MaxNumberOfMessages=10, WaitTimeSeconds=2,
                                             AttributeNames=["All"], MessageAttributeNames=["All"]).get("Messages", [])
                if len(novas) >= len(pendentes):
                    break
            if not novas:
                print(f"\nTentativa {rodada}: a fila não devolveu as mensagens -> foram para a DLQ.")
                break
            print(f"\nTentativa {rodada}: {len(novas)} mensagem(ns) recebida(s) de novo")
            falhas_rodada = _gravar_e_apagar(sqs, url_fila, novas, arq, leves)
            pendentes = [m for m in novas if m["MessageId"] in (falhas_rodada or set())]
            if not pendentes:
                break

    _mostrar_contagem(sqs, url_fila, atributos)
    print(f"\nXMLs em: {os.path.join(PASTA_GRAVACAO, 'saida')}")


ERROS_REDE = ("EndpointConnectionError", "ConnectionClosedError", "ConnectTimeoutError", "ReadTimeoutError",
              "ProxyConnectionError", "ConnectionError", "HTTPClientError")
ERROS_CREDENCIAL = ("NoCredentialsError", "PartialCredentialsError", "InvalidClientTokenId", "ExpiredToken",
                    "SignatureDoesNotMatch", "UnrecognizedClientException", "AuthFailure", "InvalidAccessKeyId")


def _tipo_erro(e):
    nome, texto = type(e).__name__, str(e)
    if nome == "SSLError" or "CERTIFICATE_VERIFY_FAILED" in texto or "SSL" in nome:
        return "ssl"
    if nome in ERROS_REDE:
        return "rede"
    if nome in ERROS_CREDENCIAL or any(c in texto for c in ERROS_CREDENCIAL):
        return "credencial"
    return "outro"


def _configurar_rede(boto3):
    """Na VDI o navegador sai pelo proxy corporativo, mas o boto3 só usa proxy se HTTPS_PROXY estiver definido.
    Se não estiver, tenta o proxy configurado no Windows. AWS_VERIFICAR_SSL=false desliga a validação do
    certificado (só neste teste local, igual ao Insomnia)."""
    import urllib.request
    proxy = os.getenv("HTTPS_PROXY") or os.getenv("https_proxy")
    if proxy:
        print(f"Proxy (HTTPS_PROXY): {proxy}")
    else:
        sistema = urllib.request.getproxies()
        proxy = sistema.get("https") or sistema.get("http")
        if proxy:
            if "://" not in proxy:
                proxy = "http://" + proxy
            os.environ["HTTPS_PROXY"] = proxy
            print(f"Proxy do Windows encontrado e usado: {proxy}")
        else:
            print("Proxy: nenhum configurado (conexão direta)")
    if os.getenv("AWS_VERIFICAR_SSL", "true").lower() == "false":
        original = boto3.client
        boto3.client = lambda *a, **k: original(*a, **dict(k, verify=False))
        import urllib3
        urllib3.disable_warnings()
        print("Validação de certificado DESLIGADA (AWS_VERIFICAR_SSL=false, só teste local)")


def _checar_credencial(boto3):
    """True = credencial ok; False = parar; None = STS inacessível pela rede (tenta a SQS mesmo assim)."""
    try:
        identidade = boto3.client("sts", region_name=REGIAO).get_caller_identity()
        print(f"Credencial AWS OK: conta {identidade['Account']}")
        return True
    except Exception as e:
        tipo = _tipo_erro(e)
        print(f"Checagem da credencial falhou: {type(e).__name__}: {str(e)[:200]}")
        if tipo == "credencial":
            _ajuda_credencial()
            return False
        if tipo == "ssl":
            _ajuda_ssl()
            return False
        if tipo == "rede":
            print("-> Erro de REDE (não de credencial): não consegui falar com o STS da AWS. Vou tentar a SQS direto.")
            return None
        return False


def _ajuda_credencial():
    print("-> Credencial ausente, errada ou expirada. Gere de novo no portal (Chaves de acesso) e cole no MESMO terminal:")
    print("   cmd: aba 'Windows' (SET ...)   |   PowerShell: aba 'PowerShell' ($Env:...)")


def _ajuda_ssl():
    print("-> Certificado: a rede da VDI inspeciona o HTTPS. Para este teste local, rode antes:")
    print("   cmd: set AWS_VERIFICAR_SSL=false      PowerShell: $Env:AWS_VERIFICAR_SSL=\"false\"")


def _ajuda_rede():
    print("-> Erro de REDE: o Python não alcança a AWS por esta rede. Na VDI, o navegador usa um proxy que o Python")
    print("   não usa sozinho. Para descobrir o proxy (cmd):")
    print('     reg query "HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Internet Settings" | findstr /i "ProxyServer AutoConfigURL"')
    print("     netsh winhttp show proxy")
    print("   Com o endereço em mãos:  set HTTPS_PROXY=http://<servidor>:<porta>   e rode de novo.")
    print("   Se só aparecer AutoConfigURL (arquivo .pac), abra esse endereço no navegador e procure a linha PROXY.")
    print("   Se não houver saída para a AWS pela VDI: teste pelo console (sqs/README.md) e pergunte ao Well como o")
    print("   time acessa a AWS por código na VDI.")


def _mostrar_contagem(sqs, url_fila, atributos):
    def contar(url):
        a = sqs.get_queue_attributes(QueueUrl=url, AttributeNames=[
            "ApproximateNumberOfMessages", "ApproximateNumberOfMessagesNotVisible"])["Attributes"]
        return int(a["ApproximateNumberOfMessages"]), int(a["ApproximateNumberOfMessagesNotVisible"])
    visiveis, em_uso = contar(url_fila)
    print(f"\nFila principal: {visiveis} disponível(is), {em_uso} aguardando nova tentativa (invisível)")
    if "RedrivePolicy" in atributos:
        nome_dlq = json.loads(atributos["RedrivePolicy"])["deadLetterTargetArn"].split(":")[-1]
        try:
            url_dlq = sqs.get_queue_url(QueueName=nome_dlq)["QueueUrl"]
            v, i = contar(url_dlq)
            print(f"DLQ {nome_dlq}: {v + i} mensagem(ns)  (console: SQS > {nome_dlq} > Enviar e receber mensagens > Pesquisar mensagens)")
        except Exception as e:
            print(f"DLQ {nome_dlq}: não consegui ler ({type(e).__name__})")


def _gravar_e_apagar(sqs, url_fila, recebidas, arq, leves):
    """Passa as mensagens para a Lambda de gravação (formato do gatilho) e apaga só as que deram certo."""
    # 3) gravação: mesmo formato do evento do gatilho SQS
    evento = {"Records": [{"messageId": m["MessageId"], "receiptHandle": m["ReceiptHandle"], "body": m["Body"],
                           "attributes": m.get("Attributes", {}), "eventSource": "aws:sqs"} for m in recebidas]}
    os.makedirs(SAIDA, exist_ok=True)
    arq_evento = os.path.join(SAIDA, "evento_sqs_recebido.json")
    with open(arq_evento, "w", encoding="utf-8") as f:
        json.dump(evento, f, ensure_ascii=False, indent=2)

    ambiente = dict(os.environ, LOG_JSON="false", DESTINO="local")
    ambiente.pop("FILA_CURVAS_URL", None)
    if leves:
        ambiente["TABLE_NAME"] = "local"
        ambiente["CONTROLE_LOCAL_ARQUIVO"] = os.path.join(os.path.dirname(os.path.abspath(arq)), "controle_local.json")
    else:
        ambiente.pop("TABLE_NAME", None)
    config_teste = os.path.join(SAIDA, "curvas_murex_teste.json")
    if os.path.exists(config_teste) and arq.startswith(SAIDA):
        ambiente["CURVAS_MUREX_CONFIG"] = config_teste
    codigo = ("import json, lambda_function as l; r = l.lambda_handler(json.load(open(r'%s', encoding='utf-8')), None); "
              "print('RESULTADO_JSON:' + json.dumps(r, ensure_ascii=False, default=str))" % arq_evento)
    proc = subprocess.run([sys.executable, "-c", codigo], cwd=PASTA_GRAVACAO, env=ambiente,
                          capture_output=True, text=True, encoding="utf-8", errors="replace")
    linha = next((l for l in proc.stdout.splitlines() if l.startswith("RESULTADO_JSON:")), None)
    if not linha:
        print("[3] A Lambda de gravação não retornou resultado. Saída:")
        print((proc.stdout + proc.stderr)[-2000:])
        return None
    resultado = json.loads(linha[len("RESULTADO_JSON:"):])
    falhas = {f["itemIdentifier"] for f in resultado.get("batchItemFailures", [])}
    print(f"[3] Lambda de gravação: {len(recebidas) - len(falhas)} ok, {len(falhas)} com erro")
    for r in resultado.get("resultados", []):
        detalhe = r.get("arquivo") or r.get("erro") or ""
        print(f"    {str(r.get('codigo_curva') or r.get('message_id'))[:20]:<22}{r.get('status'):<14}{str(detalhe)[:80]}")

    # 4) apagar só as que deram certo (ReportBatchItemFailures)
    apagadas = 0
    for m in recebidas:
        if m["MessageId"] not in falhas:
            sqs.delete_message(QueueUrl=url_fila, ReceiptHandle=m["ReceiptHandle"])
            apagadas += 1
    print(f"[4] {apagadas} mensagem(ns) apagada(s) da fila; {len(falhas)} continua(m) na fila para nova tentativa")
    return falhas


if __name__ == "__main__":
    main()
