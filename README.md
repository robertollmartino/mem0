# Mem0 Self-Hosted (OpenRouter Edition)

> Universal memory layer for AI Agents — self-hosted with OpenRouter (Gemini) instead of OpenAI.

Fork adaptado do [mem0ai/mem0](https://github.com/mem0ai/mem0) para deploy standalone via **Easypanel**.

## Stack

| Serviço | Tecnologia | Porta |
|---------|-----------|-------|
| **API** | FastAPI (Python 3.12) | 8000 |
| **Dashboard** | Next.js (Node 20) | 3000 |
| **Database** | PostgreSQL + pgvector | 5432 |

## Quick Start

```bash
# 1. Clone o repositório
git clone https://github.com/robertollmartino/mem0.git
cd mem0

# 2. Configure as variáveis de ambiente
cp .env.example .env
# Edite .env com sua OPENROUTER_API_KEY e JWT_SECRET

# 3. Suba a stack
docker compose up -d

# 4. Acesse o dashboard
# http://localhost:3000 → Setup wizard (criar admin)
```

## Configuração

### OpenRouter (LLM + Embeddings)

Este fork usa **OpenRouter** como gateway para LLM e Embeddings:

- **LLM**: `google/gemini-3-flash-preview` (via OpenRouter)
- **Embedder**: `openai/text-embedding-3-small` (via OpenRouter)

Configure no `.env`:
```env
OPENROUTER_API_KEY=sk-or-v1-...
OPENAI_BASE_URL=https://openrouter.ai/api/v1
```

### Autenticação

Auth está **habilitada por padrão**. No primeiro acesso ao dashboard:
1. Acesse `/setup` para criar o admin
2. Gere API keys (`m0sk_...`) para acesso programático

### API Usage

```bash
# Criar memória
curl -X POST https://mem0-api.servrobmar.site/memories \
  -H "X-API-Key: m0sk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "Meu nome é Roberto"}],
    "user_id": "roberto"
  }'

# Buscar memórias
curl -X POST https://mem0-api.servrobmar.site/search \
  -H "X-API-Key: m0sk_..." \
  -H "Content-Type: application/json" \
  -d '{"query": "Qual o nome do usuário?", "user_id": "roberto"}'
```

## Deploy (Easypanel)

Este repositório está configurado para deploy automático via Easypanel:

- **Projeto**: `mem0`
- **Dashboard**: `mem0.servrobmar.site`
- **API**: `mem0-api.servrobmar.site`

## Licença

Apache 2.0 — Baseado em [mem0ai/mem0](https://github.com/mem0ai/mem0)
