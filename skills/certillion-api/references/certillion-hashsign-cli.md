# CLI `certillion` — assinatura por hash

> Versão do kit: 0.9-beta | CLI: 0.5.0 | Regra: R18 do [`SKILL.md`](../SKILL.md)

O CLI `certillion` assina documentos sem enviá-los ao Certillion. Ele prepara o
documento localmente, o sistema integrado envia só o valor devolvido ao
`/oauth/signature`, e o CLI incorpora a assinatura recebida. Funciona por linha de
comando ou como serviço HTTP.

O CLI **não chama a API Certillion e não recebe tokens**. Login OAuth, sessão e
`/oauth/signature` continuam no sistema integrado, conforme as demais regras da skill.

## Instalação

1. Baixar o pacote da plataforma na página de releases do kit
   (`https://github.com/certillion/ai-integration-kit/releases`, tag `certillion-cli-v0.5.0`):

   | Plataforma | Pacote |
   |---|---|
   | Linux x64 / ARM64 (estático, qualquer distribuição) | `certillion-cli-0.5.0-x86_64-unknown-linux-musl.tar.gz` / `...-aarch64-unknown-linux-musl.tar.gz` |
   | macOS Intel / Apple Silicon | `certillion-cli-0.5.0-x86_64-apple-darwin.tar.gz` / `...-aarch64-apple-darwin.tar.gz` |
   | Windows x64 | `certillion-cli-0.5.0-x86_64-pc-windows-msvc.zip` |

   Cada pacote é um executável único, sem dependências: não exige runtime (Java, .NET,
   Python, Node), OpenSSL nem Visual C++ Redistributable. No Linux, o binário é
   totalmente estático. No Windows e no macOS, usa só bibliotecas do próprio sistema.

2. Conferir o arquivo com o `SHA256SUMS` da mesma release:

   ```bash
   sha256sum -c SHA256SUMS --ignore-missing
   ```

3. Extrair o pacote e colocar `certillion` (ou `certillion.exe`) no `PATH`.
   - `certillion version` confirma a instalação.
   - O pacote traz o `EULA.txt` (também em `certillion license`): o uso é permitido
     somente com serviços de assinatura Certillion. Traz também o
     `THIRD-PARTY-LICENSES.txt`, com as licenças dos componentes de código aberto, que
     deve acompanhar o executável quando ele for embutido e distribuído no sistema
     integrado.
   - Os binários não têm assinatura de código; macOS e Windows podem pedir
     confirmação na primeira execução.

## PDF (PAdES)

```bash
# 1. Prepara o PDF e grava o estado. Assinatura visível opcional.
certillion hashsign prepare contrato.pdf --state contrato.state.json \
  --rect 40,40,260,110 --text "Assinado digitalmente por:" --text "Nome: FULANO DE TAL"
```

A saída já traz os campos do `/oauth/signature` que este passo define:

```json
{
  "signature_standard": "PADES_HASH",
  "signature_policy": "AD_RB",
  "hashes": [{"id": "1", "hash": "AnYmovm0WGZ9...", "hash_algorithm": "SHA_256"}]
}
```

```http
# 2. O sistema integrado envia a saída do prepare, mais pki_name
POST /oauth/signature   (Authorization: Bearer <token do signatário>)
{
  "signature_standard": "PADES_HASH",
  "signature_policy": "AD_RB",
  "pki_name": "ICP_BR",
  "hashes": [{"id": "1", "hash": "AnYmovm0WGZ9...", "hash_algorithm": "SHA_256"}]
}
```

- O `hash` do PAdES é um **valor opaco**, não o SHA-256 do arquivo. Enviar os itens
  de `hashes[]` exatamente como devolvidos; qualquer alteração faz a assinatura não
  valer para o PDF.
- `alias` (nome descritivo do item) é opcional; o CLI não o preenche para não enviar
  o nome do arquivo.

```bash
# 3. Grava o raw_signature (Base64) da entrada com status.code 140 e conclui.
certillion hashsign finish --state contrato.state.json \
  --signature raw_signature.b64 -o contrato-assinado.pdf
```

```json
{"output": "contrato-assinado.pdf", "bytes": 61234, "sha256": "9f2c..."}
```

O PDF original não é alterado: a assinatura entra numa atualização incremental
acrescentada ao fim do arquivo. O resultado é um PAdES (`ETSI.CAdES.detached`) com o
certificado ICP-Brasil do signatário, validado pelo Adobe Reader sem plugins. Não é o
perfil PAdES específico da ICP-Brasil (`PADES_ICP_BR`); quando ele for exigido, usar o
`PADES_ICP_BR` com envio do documento.

### Opções do `prepare`

| Opção | Uso |
|---|---|
| `--state <arquivo>` | Onde gravar o estado (obrigatório) |
| `--policy ad-rb\|ad-rt` | Política da assinatura: `ad-rb` (padrão) ou `ad-rt`, com carimbo do tempo; devolvida em `signature_policy` |
| `--rect x1,y1,x2,y2` | Caixa da assinatura visível, em pontos a partir do canto inferior esquerdo; sem ela, a assinatura é invisível |
| `--page N` | Página da assinatura visível (começa em 1) |
| `--text "linha"` | Linha de texto da aparência (repetível); a fonte diminui até caber |
| `--image logo.jpg` | JPEG (tons de cinza ou RGB) à esquerda do texto |
| `--reason`, `--location` | Motivo e local exibidos pelos leitores de PDF |
| `--id <id>` | `id` do item em `hashes[]` (padrão `1`); único por documento em lote |
| `--reserve <bytes>` | Espaço para a assinatura (padrão 6144 em AD-RB e 16384 em AD-RT). O arquivo cresce o dobro. Se a assinatura não couber, o `finish` falha e é preciso preparar e assinar de novo |
| `--format pades\|cades` | Só para forçar o padrão: PDF vira PAdES automaticamente; outros arquivos, CAdES |

## Outros arquivos (CAdES)

Para qualquer arquivo (XML, imagens, planilhas, ZIP...), ou quando o original
precisa ficar intocado e a assinatura separada:

```bash
certillion hashsign prepare laudo.xml --state laudo.state.json
certillion hashsign finish --state laudo.state.json --signature raw.b64 -o laudo.p7s
certillion hashsign finish --state laudo.state.json --signature raw.b64 \
  -o laudo-com-conteudo.p7s --cades attached
```

```json
{
  "signature_standard": "CADES_HASH",
  "hashes": [{"id": "1", "hash": "AWoJ5me7Z66F...", "hash_algorithm": "SHA_256"}]
}
```

- O sistema integrado acrescenta `pki_name` e, se não quiser a política padrão da API,
  `signature_policy` (no CAdES, todas as políticas da API).
- Como no PAdES, o `hash` é um **valor opaco**, não o SHA-256 do arquivo. Enviar os
  itens de `hashes[]` sem alteração. Esse valor inclui o trecho final do arquivo (até
  63 bytes); o restante do conteúdo não sai do ambiente do integrador.
- Arquivo vazio é recusado (`unsupported_document`).
- `detached` (padrão) grava só a assinatura. `attached` gera um `.p7s` com o
  conteúdo dentro; a API devolve apenas a assinatura, e o CLI monta o envelope.

## Estado

- O estado guarda só o que não se descobre de novo lendo o original: o `batch`
  (padrão, política e algoritmo) e, em `documents[]`, o `id`, o caminho do arquivo
  (relativo ao estado) e as escolhas da assinatura (posição, texto, imagem, hora,
  reserva). É opaco: persistir como recebido até o `finish`.
- O `finish` refaz a montagem a partir do original e do estado. Sem o arquivo na
  linha de comando, usa o caminho gravado no estado.
- Em retomadas, usar o mesmo estado e o mesmo `raw_signature`; não repetir o
  `/oauth/signature`.
- O `finish` recusa com `signature_mismatch`: assinatura feita sobre outro valor,
  arquivo alterado depois do `prepare` ou estado de outro documento.

## Lote: vários documentos numa chamada

O CLI prepara **um arquivo por vez**, mas a saída e o estado já usam listas
(`hashes[]` e `documents[]`). Para pedir várias assinaturas numa única chamada
(uma aprovação do signatário):

1. Rodar um `prepare` por arquivo, com `--id` **único** em cada um e a mesma
   `--policy`:
   ```bash
   certillion hashsign prepare contrato.pdf --id 1 --state contrato.state.json
   certillion hashsign prepare aditivo.pdf  --id 2 --state aditivo.state.json --rect 40,40,260,110 --text "..."
   ```
2. **Unificar as saídas:** conferir que `signature_standard` e `signature_policy` são
   iguais e concatenar os itens de `hashes[]` num único `/oauth/signature`. Não
   misturar PDF (`PADES_HASH`) com outros arquivos (`CADES_HASH`) na mesma chamada.
3. **Unificar os estados:** conferir que o `batch` é igual em todos e concatenar os
   `documents[]` num único estado, com o mesmo `version`. Guardar o estado
   unificado na mesma pasta dos estados de origem (os caminhos dos documentos são
   relativos a ela) ou informar o arquivo no `finish`.
4. Na resposta, casar cada `signatures[]` pelo `id` (a ordem pode mudar) e, para
   cada entrada com `status.code` 140, concluir:
   ```bash
   certillion hashsign finish --state lote.state.json --id 2 \
     --signature raw-2.b64 -o aditivo-assinado.pdf
   ```
   Entradas recusadas são tratadas uma a uma (R4); as demais seguem.

## Erros

Erros na execução saem em JSON no stderr, por exemplo
`{"error": "signature_mismatch", "message": "..."}`, com código de saída próprio.
Erros na linha de comando (opção ou comando desconhecido, valor inválido, argumento
faltando) saem em texto no stderr, com saída 2: o que está errado, a correção sugerida
("tip: a similar argument exists: '--state'"), a linha de uso e onde ver a ajuda.

| Saída | `error` | Significado |
|---|---|---|
| 2 | `invalid_request` (texto, nos erros da linha de comando) | Parâmetros inválidos |
| 3 | `unsupported_document` | PDF criptografado, documento certificado sem permissão de alteração (DocMDP P=1), JPEG CMYK, PDF malformado, arquivo vazio (CAdES) |
| 4 | `signature_mismatch` | Assinatura, estado e arquivo não correspondem |
| 5 | `io_error` | Erro de leitura ou gravação |
| 6 | `forbidden` | Caminho não permitido (serviço) |
| 7 | `output_exists` | Saída já existe; usar `--overwrite` para substituir |
| 8 | `not_found` | Documento enviado ao serviço desconhecido ou expirado |

## Serviço HTTP (`certillion serve`)

Para chamar por HTTP em vez de executar o binário. O documento pode ir **no
pedido** (o serviço pode rodar em outra máquina, e o arquivo pode ser gerado em
memória) ou ser indicado por **caminho**, quando o serviço tem acesso às pastas.

```bash
certillion serve --port 8787                          # só envio e download
certillion serve --port 8787 --root /srv/documentos   # também caminhos
```

| Parâmetro | Uso |
|---|---|
| `--port` | Porta TCP (obrigatório) |
| `--root <pasta>` | Pasta que os pedidos podem indicar por caminho (repetível); sem ela, só envio e download |
| `--token` | Exige `Authorization: Bearer <token>`; também por `CERTILLION_SERVE_TOKEN` |
| `--listen` | Endereço (padrão `127.0.0.1`, só a própria máquina); outro endereço só com `--token` |
| `--localhost-only` | Trava em conexões locais, mesmo com `--listen`; também por `CERTILLION_LOCALHOST_ONLY=1` |

### Documento no pedido

```bash
# 1. Envia o arquivo
curl -s http://127.0.0.1:8787/v1/documents -H 'Content-Type: application/pdf' \
  --data-binary @contrato.pdf
# -> {"document": "doc_3f9c...", "bytes": 58210}

# 2. Prepara: mesmas opções do CLI, em JSON
curl -s http://127.0.0.1:8787/v1/hashsign/prepare -H 'Content-Type: application/json' \
  -d '{"input": "doc_3f9c...", "rect": [40, 40, 260, 110],
       "text": ["Assinado digitalmente por:", "Nome: FULANO DE TAL"]}'
# -> {"signature_standard": "PADES_HASH", "signature_policy": "AD_RB", "hashes": [{"id": "1", ...}]}

# 3. Conclui com o raw_signature: o serviço guardou o estado
curl -s http://127.0.0.1:8787/v1/hashsign/finish -H 'Content-Type: application/json' \
  -d '{"input": "doc_3f9c...", "signature": "<raw_signature>"}'
# -> {"document": "doc_81ab...", "bytes": 61234, "sha256": "..."}

# 4. Baixa o PDF assinado e, se quiser, apaga os documentos
curl -s http://127.0.0.1:8787/v1/documents/doc_81ab... -o contrato-assinado.pdf
curl -s -X DELETE http://127.0.0.1:8787/v1/documents/doc_3f9c...
```

- Envio com `Content-Type` `application/pdf`, `application/octet-stream` ou
  `image/jpeg`, até 2 GiB.
- Para a assinatura visível com imagem, enviar o JPEG e usar o id em `"image"`.
- Os documentos ficam numa pasta temporária do serviço e são apagados 1 hora após o
  último uso, ou com `DELETE`.

### Documento por caminho (com `--root`)

```bash
curl -s http://127.0.0.1:8787/v1/hashsign/prepare -H 'Content-Type: application/json' \
  -d '{"input": "/srv/documentos/contrato.pdf"}'
curl -s http://127.0.0.1:8787/v1/hashsign/finish -H 'Content-Type: application/json' \
  -d '{"input": "/srv/documentos/contrato.pdf", "state": {...}, "signature": "<raw_signature>",
       "output": "/srv/documentos/contrato-assinado.pdf"}'
```

- Os caminhos devem ser absolutos e ficar dentro de `--root`. Links simbólicos e
  `..` que saiam da pasta são recusados.
- Por caminho, o `prepare` devolve também o `state`, que o chamador guarda e envia no
  `finish`. Com documento enviado, o serviço guarda o estado.

### Regras comuns

- Requisições com `Origin` (navegadores) são recusadas: o serviço atende outros
  processos, não páginas web.
- Os endpoints JSON exigem `Content-Type: application/json`.
- `prepare` aceita `"id"`; `finish` aceita `"id"` (estado com vários documentos),
  `"cades": "attached"` e `"overwrite": true`.
- `GET /v1/health` responde `{"status": "ok"}`.
- Os erros usam o mesmo JSON do CLI, com HTTP 400, 403, 404, 409, 422 ou 500.

## Limites

- Somente SHA-256; arquivo PDF de até 4 GiB.
- Políticas PAdES AD-RB e AD-RT. AD-RC e AD-RA não estão disponíveis neste modo:
  exigem gravar no PDF, depois da assinatura, os dados de validação (DSS) e, no
  AD-RA, o carimbo do tempo do documento. Para elas, usar o fluxo `PADES` com envio
  do documento.
- Não assina PDF criptografado.
- O texto da assinatura visível é montado pelo integrador; os marcadores do servidor
  (`$CERT_CN_WO_CPF$`) não existem neste modo.
