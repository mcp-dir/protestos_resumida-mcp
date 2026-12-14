---
name: protestos_resumida-mcp
description: Skill da REST API do Protestos Nacional (Resumida) na MCP.AI: 1 endpoint em /api/protestos_resumida. Informa se constam ou não protestos em cartórios de todo o Brasil para um CPF ou CNPJ, sem quantidade, valores ou títulos. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Protestos Nacional (Resumida) — REST API skill

Você tem acesso à **Protestos Nacional (Resumida)** REST API na MCP.AI.

> Informa se constam ou não protestos em cartórios de todo o Brasil para um CPF ou CNPJ, sem quantidade, valores ou títulos. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/protestos_resumida
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/protestos_resumida/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/protestos_resumida/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `protestos_resumida_consultar`

Informa se constam ou não protestos em cartórios de todo o Brasil para um CPF ou CNPJ, sem quantidade, valores ou títulos. _(POST /api/protestos_resumida/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Cnpj` | string | Não | CNPJ a consultar (só números). Informe CNPJ ou CPF. |
| `Cpf` | string | Não | CPF a consultar (só números). Informe CPF ou CNPJ. |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_protestos_resumida` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
