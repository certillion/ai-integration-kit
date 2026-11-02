# CLI `certillion` — assinatura por hash

> Versão do kit: 0.8-beta | CLI: 0.1.1 | Regra: R18 do [`SKILL.md`](../SKILL.md)

O CLI `certillion` permite assinar sem enviar o documento ao Certillion: o integrador
calcula o hash localmente, envia só o hash ao `/oauth/signature` e incorpora a
assinatura devolvida. Funciona por linha de comando ou como serviço HTTP local.

O CLI **não chama a API Certillion e não recebe tokens**. Login OAuth, sessão e
`/oauth/signature` continuam no sistema integrado, conforme as demais regras da skill.

## Instalação

1. Baixar o pacote da plataforma na página de releases do kit
   (`https://github.com/certillion/ai-integration-kit/releases`, tag `certillion-cli-v0.1.1`):

   | Plataforma | Pacote |
   |---|---|
   | Linux x64 / ARM64 (estático) | `certillion-cli-0.1.1-x86_64-unknown-linux-musl.tar.gz` / `...-aarch64-unknown-linux-musl.tar.gz` |
   | macOS Intel / Apple Silicon | `certillion-cli-0.1.1-x86_64-apple-darwin.tar.gz` / `...-aarch64-apple-darwin.tar.gz` |
   | Windows x64 | `certillion-cli-0.1.1-x86_64-pc-windows-msvc.zip` |

2. Conferir o arquivo com o `SHA256SUMS` da mesma release:

   ```bash
   sha256sum -c SHA256SUMS --ignore-missing
   ```

3. Extrair e colocar `certillion` (ou `certillion.exe`) no `PATH` do servidor.
   `certillion version` confirma a instalação. O pacote traz o `EULA.txt`
   (`certillion license`): o uso é permitido somente com serviços de assinatura
   Certillion. Os binários não têm assinatura de código; macOS e Windows podem pedir
   confirmação na primeira execução.

## Fluxo de assinatura de PDF (PAdES)

```bash
# 1. Prepara: devolve a entrada de hashes[] e grava o estado. Assinatura visível opcional.
certillion hashsign prepare contrato.pdf --format pades --state contrato.state.json \
  --rect 40,40,260,110 --text "Assinado digitalmente por:" --text "Nome: FULANO DE TAL"
```

```json
{
  "format": "pades",
  "hash": "q0Vb...=",
  "hash_algorithm": "2.16.840.1.101.3.4.2.1",
  "hash_entry": {
    "hash": "q0Vb...=",
    "hash_algorithm": "2.16.840.1.101.3.4.2.1",
    "metadata": {"version": 1, "signature_standard": "PADES", "mime_type": "application/pdf",
                 "size": 61234, "pages": 3, "generator": "certillion-cli/0.1.1"}
  },
  "state": "contrato.state.json"
}
```

```http
# 2. O sistema integrado envia o hash_entry como item de hashes[], com id e alias
POST /oauth/signature   (Authorization: Bearer <token do signatário>)
{
  "signature_standard": "CADES",
  "signature_policy": "AD_RB",
  "pki_name": "ICP_BR",
  "detached": true,
  "hashes": [{"id": "1", "alias": "contrato", "hash": "q0Vb...=",
              "hash_algorithm": "2.16.840.1.101.3.4.2.1",
              "metadata": {"version": 1, "signature_standard": "PADES", "mime_type": "application/pdf",
                           "size": 61234, "pages": 3, "generator": "certillion-cli/0.1.1"}}]
}
```

`metadata` declara o padrão, o tipo, as páginas e o tamanho final do documento
assinado (no CAdES, o tamanho do arquivo). Enviá-la exatamente como o `prepare`
devolveu: no PDF, os mesmos dados ficam gravados dentro da assinatura (dicionário
`/Certillion`, junto de `/Prop_Build`), e a licença de uso (EULA) exige o envio fiel.
O nome do documento não faz parte dos metadados.

```bash
# 3. Grava raw_signature (Base64) da entrada com status.code 140 e conclui.
certillion hashsign finish contrato.pdf --state contrato.state.json \
  --signature raw_signature.b64 -o contrato-assinado.pdf
```

```json
{"output": "contrato-assinado.pdf", "bytes": 61234, "sha256": "9f2c..."}
```

O PDF original não é alterado: a assinatura entra numa atualização incremental
acrescentada ao fim do arquivo, e o resultado é um PDF assinado com
`SubFilter ETSI.CAdES.detached` (`--subfilter adbe` usa `adbe.pkcs7.detached`).

### Opções do `prepare`

| Opção | Uso |
|---|---|
| `--format pades\|cades` | `pades` para PDF; `cades` para qualquer arquivo |
| `--state <arquivo>` | Onde gravar o estado (obrigatório) |
| `--rect x1,y1,x2,y2` | Caixa da assinatura visível, em pontos a partir do canto inferior esquerdo; sem ela, a assinatura é invisível |
| `--page N` | Página da assinatura visível (começa em 1) |
| `--text "linha"` | Linha de texto da aparência (repetível); a fonte diminui até caber |
| `--image logo.jpg` | JPEG (tons de cinza ou RGB) à esquerda do texto |
| `--font-size`, `--reason`, `--location`, `--field-name`, `--signing-time` | Ajustes da aparência e do dicionário de assinatura |
| `--reserve <bytes>` | Espaço reservado para a assinatura (padrão 16384) |

## Fluxo CAdES (qualquer arquivo)

```bash
certillion hashsign prepare laudo.xml --format cades --state laudo.state.json
# /oauth/signature igual ao PAdES, com o hash devolvido
certillion hashsign finish laudo.xml --state laudo.state.json --signature raw.b64 -o laudo.p7s
certillion hashsign finish laudo.xml --state laudo.state.json --signature raw.b64 -o laudo-com-conteudo.p7s --cades attached
```

`detached` (padrão) grava a assinatura separada do arquivo; `attached` inclui o
conteúdo dentro do `.p7s`.

## Estado

O estado guarda a parte que o `prepare` montou para o PDF (com data, campo e
aparência), o hash enviado e o tamanho e SHA-256 do original. É opaco: persistir
como recebido, junto com a intenção e a transação, até o `finish`. Em retomadas,
usar o mesmo estado e o mesmo `raw_signature`; não repetir o `/oauth/signature`.

O `finish` recusa (`signature_mismatch`): assinatura feita sobre outro hash, arquivo
alterado depois do `prepare` ou estado de outro documento.

## Erros

Erros saem em JSON no stderr, por exemplo
`{"error": "signature_mismatch", "message": "..."}`, com código de saída próprio:

| Saída | `error` | Significado |
|---|---|---|
| 2 | `invalid_request` | Parâmetros inválidos |
| 3 | `unsupported_document` | Não é PDF, PDF criptografado, documento certificado sem permissão de alteração (DocMDP P=1), JPEG CMYK, PDF malformado |
| 4 | `signature_mismatch` | Assinatura, estado e arquivo não correspondem |
| 5 | `io_error` | Erro de leitura ou gravação |
| 6 | `forbidden` | Caminho fora das pastas permitidas (modo servidor) |
| 7 | `output_exists` | Saída já existe; usar `--overwrite` para substituir |

## Serviço local (`certillion serve`)

Para chamar por HTTP em vez de executar o binário. As requisições levam **caminhos**
de arquivo, não o conteúdo; o processo precisa ter acesso às pastas.

```bash
certillion serve --port 8787 --root /srv/documentos --localhost-only
```

| Parâmetro | Uso |
|---|---|
| `--port` | Porta TCP (obrigatório) |
| `--root <pasta>` | Pasta que o serviço pode ler e gravar (obrigatório, repetível); caminhos fora dela são recusados |
| `--localhost-only` | Aceita só conexões locais; também por `CERTILLION_LOCALHOST_ONLY=1` |
| `--listen` | Endereço (padrão `127.0.0.1`) |
| `--token` | Exige `Authorization: Bearer <token>`; também por `CERTILLION_SERVE_TOKEN` |

```bash
curl -s http://127.0.0.1:8787/v1/hashsign/prepare -H 'Content-Type: application/json' \
  -d '{"input": "/srv/documentos/contrato.pdf", "format": "pades",
       "rect": [40, 40, 260, 110], "text": ["Assinado digitalmente por:", "Nome: FULANO DE TAL"]}'
# -> {"format": "pades", "hash": "...", "hash_algorithm": "...", "hash_entry": {...}, "state": {...}}

curl -s http://127.0.0.1:8787/v1/hashsign/finish -H 'Content-Type: application/json' \
  -d '{"input": "/srv/documentos/contrato.pdf", "output": "/srv/documentos/contrato-assinado.pdf",
       "state": {...}, "signature": "<raw_signature>"}'
# -> {"output": "...", "bytes": 61234, "sha256": "..."}
```

- Caminhos absolutos, dentro de `--root`; links simbólicos que saem da pasta são recusados.
- `Content-Type: application/json` é obrigatório e requisições com `Origin`
  (navegadores) são recusadas: o serviço é para processos locais.
- `finish` aceita `"cades": "attached"` e `"overwrite": true`. `GET /v1/health` responde
  `{"status": "ok"}`.
- Erros usam o mesmo JSON do CLI, com HTTP 400, 403, 409, 422 ou 500.

## Limites

Somente SHA-256. Não adiciona dados de validação de longo prazo (AD-RT/RV/RA) nem
assina PDF criptografado. O texto da assinatura visível é montado pelo integrador.
