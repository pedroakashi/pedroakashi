r"""
Diagnóstico: por que a API de pontos responde "Curva não existe ou não possui pontos para o dia solicitado"?

Testa várias combinações de uma vez, contra a API REAL de DEV (rodar na VDI):
  - curvas: CUD, CUI, ITLUP + duas de controle (BRL_KLm0_RM01 e BRL_BRm0, a do exemplo da documentação)
  - datas: os últimos N dias úteis + datas de 2024 (o cadastro de DEV foi atualizado em 20/09/2024 e o
    exemplo da documentação usa 11/11/2024)
  - com e sem filtro_vertices=true
  - formato da data yyyymmdd e yyyy-mm-dd
  - endpoints de apoio: statuspontos e verticecurvas

  python diagnostico_pontos.py

Só usa a biblioteca padrão do Python (não precisa de pip). Pede o client secret na hora e não salva.
Não imprime token nem secret. Validação de certificado desligada só neste teste local (igual ao Insomnia).
As respostas com dados ficam em respostas_reais/diagnostico_*.json.
"""
import base64
import getpass
import gzip
import json
import os
import ssl
import time
import urllib.error
import urllib.parse
import urllib.request
import uuid
from datetime import date, timedelta

PASTA = os.path.dirname(os.path.abspath(__file__))
SAIDA = os.path.join(PASTA, "respostas_reais")
URL_STS = os.getenv("URLSts", "https://des-sts-int.mbi.cloud.ihf").rstrip("/") + "/api/oauth/token"
URL_CURVAS = os.getenv("URL_IM8_CURVAS", "https://curvas-v1-distribuiprecoscorporativos.api-sp.dev.aws.cloud.ihf").rstrip("/") + "/curvas/v1"
CLIENT_ID_DEV = "b0dfd2ba-166c-4dde-864d-52fbc654824e"
CURVAS = ["ITLUP_KLm0_RM01", "CUD_KLm0_RM01", "CUI_KLm0_RM01", "BRL_KLm0_RM01", "BRL_BRm0"]
DATAS_2024 = ["20241111", "20241001", "20240920", "20240919", "20240102"]
CTX = ssl._create_unverified_context()


class Sessao:
    def __init__(self, client_id, secret):
        self.client_id, self.secret = client_id, secret
        self.token, self.expira = None, 0

    def _novo_token(self):
        corpo = urllib.parse.urlencode({"grant_type": "client_credentials", "client_id": self.client_id,
                                        "client_secret": self.secret}).encode()
        pedido = urllib.request.Request(URL_STS, data=corpo, method="POST",
                                        headers={"Content-Type": "application/x-www-form-urlencoded"})
        with urllib.request.urlopen(pedido, context=CTX, timeout=20) as r:
            bruto = r.read()
            if (r.headers.get("Content-Encoding") or "").lower() == "gzip":
                bruto = gzip.decompress(bruto)
            dados = json.loads(bruto.decode())
        self.token = dados["access_token"]
        self.expira = time.time() + int(dados.get("expires_in", 300)) - 30
        parte = self.token.split(".")[1]
        scope = json.loads(base64.urlsafe_b64decode(parte + "=" * (-len(parte) % 4))).get("scope")
        return scope

    def get(self, caminho, params):
        if time.time() > self.expira:
            self._novo_token()
        url = f"{URL_CURVAS}/{caminho}" + ("?" + urllib.parse.urlencode(params) if params else "")
        pedido = urllib.request.Request(url, headers={
            "Authorization": "Bearer " + self.token, "x-itau-apikey": self.client_id,
            "x-itau-correlationID": str(uuid.uuid4()), "Accept-Encoding": "gzip"})
        try:
            resposta = urllib.request.urlopen(pedido, context=CTX, timeout=30)
        except urllib.error.HTTPError as e:
            resposta = e
        conteudo = resposta.read()
        if (resposta.headers.get("Content-Encoding") or "").lower() == "gzip":
            conteudo = gzip.decompress(conteudo)
        texto = conteudo.decode("utf-8", errors="replace")
        try:
            corpo = json.loads(texto)
        except ValueError:
            corpo = texto
        return resposta.status, corpo, url


def dias_uteis(n):
    dia, saida = date.today(), []
    while len(saida) < n:
        dia -= timedelta(days=1)
        if dia.weekday() < 5:
            saida.append(dia.strftime("%Y%m%d"))
    return saida


def resumo(status, corpo):
    if status != 200:
        return f"HTTP {status}", str(corpo)[:70]
    if isinstance(corpo, dict) and "success" in corpo:
        if corpo.get("success"):
            pontos = corpo.get("result") or []
            vert = sum(1 for p in pontos if isinstance(p, dict) and int(p.get("indicadorVertice") or 0) == 1)
            return "COM DADOS", f"{len(pontos)} pontos ({vert} vértices)"
        return "sem dados", "; ".join(map(str, corpo.get("errors") or []))[:70]
    return "200", str(corpo)[:70]


def salvar(nome, corpo):
    os.makedirs(SAIDA, exist_ok=True)
    caminho = os.path.join(SAIDA, nome)
    with open(caminho, "w", encoding="utf-8") as f:
        json.dump(corpo, f, ensure_ascii=False, indent=2)
    return caminho


def main():
    print("=" * 96)
    print("DIAGNÓSTICO DA API DE PONTOS (DEV)")
    print("=" * 96)
    client_id = input(f"Client ID [{CLIENT_ID_DEV}]: ").strip() or CLIENT_ID_DEV
    secret = getpass.getpass("Client secret de DEV (não aparece ao digitar/colar): ").strip()
    n = int(input("Quantos dias úteis para trás testar [10]: ").strip() or "10")
    extras = input("Curvas extras para incluir (nomes separados por vírgula, Enter = nenhuma): ").strip()
    curvas = CURVAS + [c.strip() for c in extras.split(",") if c.strip()]
    datas = dias_uteis(n) + DATAS_2024

    s = Sessao(client_id, secret)
    try:
        scope = s._novo_token()
    except Exception as e:
        print(f"\nFalha ao gerar o token: {e}")
        return
    print(f"\nToken OK. scope: {scope}\n")

    achados = {}
    print(f"{'Curva':<18}{'Data':<10}{'Filtro':<8}{'Resultado':<12}Detalhe")
    print("-" * 96)
    for curva in curvas:
        for d in datas:
            status, corpo, url = s.get(f"pontoscurvas/{urllib.parse.quote(curva, safe='')}", {"data_execucao": d})
            r, det = resumo(status, corpo)
            if r != "sem dados":
                print(f"{curva:<18}{d:<10}{'não':<8}{r:<12}{det}")
            if r == "COM DADOS":
                achados.setdefault(curva, d)
                salvar(f"diagnostico_{curva}_{d}.json", corpo)
                st2, c2, _ = s.get(f"pontoscurvas/{urllib.parse.quote(curva, safe='')}",
                                   {"data_execucao": d, "filtro_vertices": "true"})
                r2, det2 = resumo(st2, c2)
                print(f"{curva:<18}{d:<10}{'sim':<8}{r2:<12}{det2}")
                break                                            # achou a data mais recente: próxima curva
            if status in (401, 403):
                print("  -> sem permissão: o problema é acesso, não dado. Parando esta curva.")
                break
        else:
            print(f"{curva:<18}{'—':<10}{'não':<8}{'sem dados':<12}nenhuma das {len(datas)} datas testadas tem pontos")

    print("\n--- Formato da data (ITLUP, primeira data testada) ---")
    for d in (datas[0], f"{datas[0][:4]}-{datas[0][4:6]}-{datas[0][6:]}"):
        status, corpo, url = s.get("pontoscurvas/ITLUP_KLm0_RM01", {"data_execucao": d})
        print(f"  data_execucao={d:<12} -> {' | '.join(resumo(status, corpo))}")

    print("\n--- Endpoints de apoio (status e vértices) ---")
    for caminho, params in [("statuspontos/ITLUP_KLm0_RM01", {}),
                            ("statuspontos/ITLUP_KLm0_RM01", {"data_execucao": datas[0]}),
                            ("verticecurvas/ITLUP_KLm0_RM01", {}),
                            ("verticecurvas/ITLUP_KLm0_RM01", {"data_execucao": datas[0]})]:
        status, corpo, url = s.get(caminho, params)
        nome = caminho.replace("/", "_") + ("_" + params["data_execucao"] if params else "")
        if status == 200:
            salvar(f"diagnostico_{nome}.json", corpo)
        print(f"  {caminho} {params or ''} -> HTTP {status}: {str(corpo)[:110]}")

    print("\n" + "=" * 96)
    print("CONCLUSÃO")
    if not achados:
        print("Nenhuma curva teve pontos em nenhuma data testada, nem a do exemplo da documentação (BRL_BRm0).")
        print("-> Provável: DEV sem carga de pontos (ou sem pontos para esta aplicação). Perguntar ao time de curvas.")
    else:
        for c, d in achados.items():
            print(f"  {c}: tem pontos em {d}  (resposta salva em respostas_reais)")
        faltam = [c for c in curvas if c not in achados]
        if faltam:
            print(f"  Sem pontos em nenhuma data: {', '.join(faltam)}")
        print("-> A API e o acesso funcionam; o que falta é dado dessas curvas/datas em DEV.")
        print("   Rode o teste_real.py com uma data acima para validar o código com dado real.")
    print("Me mande esta tela e os arquivos respostas_reais/diagnostico_*.json.")


if __name__ == "__main__":
    main()
