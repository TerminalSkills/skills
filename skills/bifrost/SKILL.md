---
name: bifrost
description: >-
  Bifrost is an open-source, self-hosted AI gateway that puts 20+ LLM providers (OpenAI, Anthropic,
  AWS Bedrock, Google Vertex and Gemini, Azure, Mistral, Groq, Ollama, vLLM) behind one
  OpenAI-compatible API. Use when someone asks to "set up an AI gateway", "Bifrost", "LLM proxy",
  "route between OpenAI and Anthropic", "LLM fallback", "virtual keys and budgets", "semantic cache
  for LLM calls", "MCP gateway", or "run Claude Code or Codex through a gateway". Covers setup,
  providers, fallbacks, load balancing, virtual keys, caching, observability and MCP.
license: Apache-2.0
compatibility: "Runs as a self-hosted service in Docker. Any OpenAI, Anthropic or GenAI SDK client can call it. Semantic caching needs a vector store such as Redis."
metadata:
  author: Swpn0neel
  version: "1.0.0"
  category: data-ai
  tags: "bifrost, ai-gateway, llm-proxy, mcp-gateway, multi-model"
  repository: https://github.com/maximhq/bifrost
---

# Bifrost

## Overview

[Bifrost](https://github.com/maximhq/bifrost) is an open-source (Apache-2.0), self-hosted AI gateway written in Go. It puts 20+ providers (OpenAI, Anthropic, AWS Bedrock, Google Vertex and Gemini, Azure OpenAI, Mistral, Groq, Ollama, vLLM and others) behind one OpenAI-compatible API, and adds fallbacks, weighted load balancing, virtual keys with budgets and rate limits, semantic caching, request logging, Prometheus and OpenTelemetry export, and an MCP gateway. Applications keep their existing SDKs and change only the base URL. Documentation: https://docs.getbifrost.ai

## Instructions

### 1. Start the gateway

```bash
# .env (git-ignored) holds OPENAI_API_KEY, ANTHROPIC_API_KEY,
# BIFROST_ADMIN_USERNAME and BIFROST_ADMIN_PASSWORD

# v2.9.1, pinned by digest; data persists in ./data; reachable from this machine only
docker run -p 127.0.0.1:8080:8080 --env-file .env -v "$(pwd)/data:/app/data" \
  maximhq/bifrost:v2.9.1@sha256:f258ac001ad64e708be5b477f1648683cc1edc6dbe693aa48195a0526caa7fac
```

- The gateway and web UI listen on port 8080 (change it with `-e APP_PORT=...` plus `-p`). Open http://localhost:8080.
- For another release, pull its tag and read the digest with `docker image inspect --format '{{index .RepoDigests 0}}' maximhq/bifrost:<version>`.
- **Bifrost 2.x locks the management API (`/api/*`) and `/metrics` until an admin exists.** Without one, every call returns `403` ("dashboard auth is not configured"). Define the admin in `config.json` (step 2), or start Bifrost with `BIFROST_SETUP_TOKEN` set and create the admin in the dashboard under Workspace → Config → Security.
- The management calls below use HTTP Basic auth with that admin account.

### 2. Add providers

Use the web UI (Model Providers page), the management API, or `config.json` in the mounted `./data` folder, read at startup:

```json
{
  "$schema": "https://www.getbifrost.ai/schema",
  "governance": {
    "auth_config": {
      "is_enabled": true,
      "admin_username": "env.BIFROST_ADMIN_USERNAME",
      "admin_password": "env.BIFROST_ADMIN_PASSWORD"
    }
  },
  "providers": {
    "openai": {
      "keys": [{ "name": "openai-1", "value": "env.OPENAI_API_KEY", "models": ["*"], "weight": 1.0 }]
    },
    "anthropic": {
      "keys": [{ "name": "anthropic-1", "value": "env.ANTHROPIC_API_KEY", "models": ["*"], "weight": 1.0 }]
    }
  }
}
```

To add a provider to a running gateway, create it first and then add its key:

```bash
set -a; . ./.env; set +a   # load the admin credentials into this shell
curl -u "$BIFROST_ADMIN_USERNAME:$BIFROST_ADMIN_PASSWORD" -X POST http://localhost:8080/api/providers \
  -H "Content-Type: application/json" -d '{"provider": "groq"}'
curl -u "$BIFROST_ADMIN_USERNAME:$BIFROST_ADMIN_PASSWORD" -X POST http://localhost:8080/api/providers/groq/keys \
  -H "Content-Type: application/json" \
  -d '{"name": "groq-1", "value": "env.GROQ_API_KEY", "models": ["*"], "weight": 1.0}'
```

- `POST /api/providers` ignores a `keys` array in its body and still returns `200`, so always add keys through `/api/providers/{provider}/keys`.

- `env.VAR_NAME` reads the secret from the gateway's environment. Never inline real keys.
- `"models": ["*"]` allows every model on that key; an empty list denies all models.

### 3. Send requests

Address models as `provider/model` on the OpenAI-compatible endpoint. A new instance requires a virtual key on every request (create one in step 5):

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" -H "x-bf-vk: sk-bf-..." \
  -d '{"model": "openai/gpt-6-luna", "messages": [{"role": "user", "content": "Hello"}]}'
```

Existing SDKs only change their base URL:

| Client | Base URL |
|---|---|
| Any OpenAI-compatible client | `http://localhost:8080/v1` |
| OpenAI SDK | `http://localhost:8080/openai` |
| Anthropic SDK | `http://localhost:8080/anthropic` |
| Google GenAI SDK | `http://localhost:8080/genai` |
| LangChain | `http://localhost:8080/langchain` |

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8080/openai", api_key="sk-bf-...")  # Bifrost virtual key
reply = client.chat.completions.create(
    model="anthropic/claude-sonnet-5-5",  # any configured provider through the same client
    messages=[{"role": "user", "content": "Summarize this ticket in one line."}],
)
```

### 4. Add fallbacks, retries and load balancing

- **Fallbacks:** list backup models in the request body. Each is tried in order after the primary fails, with its own retry budget.

  ```json
  {"model": "openai/gpt-6-luna", "messages": [{"role": "user", "content": "Hi"}], "fallbacks": ["anthropic/claude-sonnet-5-5", "gemini/gemini-3.5-flash"]}
  ```

- **Retries:** set per provider in `network_config` (`"max_retries": 3`, `"retry_backoff_initial": 500`, `"retry_backoff_max": 5000`). The default is 0 retries. Keys rejected for credentials, quota or model access always move on to the next key; rotating away from a rate-limited (`429`) key needs `max_retries` above 0 and more than one key.
- **Key load balancing:** give a provider several keys with different `weight` values; Bifrost picks keys by weighted random selection.
- **Provider load balancing:** weight providers inside a virtual key's `provider_configs` (next step).

### 5. Govern access with virtual keys

Virtual keys (`sk-bf-...`) carry provider and model allowlists, budgets and rate limits:

```bash
set -a; . ./.env; set +a
curl -u "$BIFROST_ADMIN_USERNAME:$BIFROST_ADMIN_PASSWORD" -X POST http://localhost:8080/api/governance/virtual-keys \
  -H "Content-Type: application/json" \
  -d '{
    "name": "support-bot",
    "provider_configs": [
      {"provider": "openai", "weight": 0.7, "allowed_models": ["gpt-6-luna"], "key_ids": ["*"]},
      {"provider": "anthropic", "weight": 0.3, "allowed_models": ["claude-sonnet-5-5"], "key_ids": ["*"]}
    ],
    "budgets": [{"max_limit": 100.00, "reset_duration": "1M"}],
    "rate_limit": {"request_max_limit": 100, "request_reset_duration": "1m", "token_max_limit": 10000, "token_reset_duration": "1h"},
    "is_active": true
  }'
```

- The response carries the key in `virtual_key.value`. Clients send it as `x-bf-vk`, `Authorization: Bearer`, `x-api-key` (Anthropic style) or `x-goog-api-key` (Gemini style).
- New instances reject inference without a virtual key (`401`, `virtual_key_required`). An instance upgraded from 1.x keeps its stored setting, so set `"client": {"enforce_auth_on_inference": true}` in `config.json` to be sure.
- A virtual key with no `provider_configs` denies every provider. Budgets can also be set on teams and customers above the key.

### 6. Enable semantic caching

Caching needs a vector store (Redis/Valkey, Weaviate, Qdrant or Pinecone) and the `semantic_cache` plugin:

```json
{
  "vector_store": {"enabled": true, "type": "redis", "config": {"addr": "localhost:6379"}},
  "plugins": [{
    "name": "semantic_cache",
    "enabled": true,
    "config": {"provider": "openai", "embedding_model": "text-embedding-3-small", "dimension": 1536, "threshold": 0.85, "ttl": 300}
  }]
}
```

- A request is cached only when it carries an `x-bf-cache-key` header (or the plugin sets `default_cache_key`). This is the most common reason nothing gets cached.
- For exact-match caching with no embedding calls, use hash mode: `"config": {"dimension": 1, "ttl": 1800}`.

### 7. Observe traffic

- Every request is logged with provider, model, tokens, cost and latency in the web UI at http://localhost:8080/logs.
- Prometheus metrics are served at `/metrics`, behind the same admin auth; give the scraper `basic_auth` credentials.
- The `otel` plugin exports GenAI-convention spans to any OTLP collector (Grafana, Datadog, Honeycomb, Langfuse and others):

  ```json
  {"plugins": [{"name": "otel", "enabled": true, "config": {"collector_url": "http://otel-collector:4318/v1/traces", "trace_type": "genai_extension", "protocol": "http"}}]}
  ```

### 8. Use the MCP gateway

Bifrost connects to MCP servers (STDIO, HTTP or SSE) and re-exposes their tools at `/mcp`:

```json
{
  "mcp": {
    "client_configs": [
      {"name": "mslearn", "connection_type": "http", "connection_string": "https://learn.microsoft.com/api/mcp", "auth_type": "none", "tools_to_execute": ["*"]}
    ]
  }
}
```

```bash
# Connect Claude Code to every tool Bifrost exposes
claude mcp add --transport http bifrost http://localhost:8080/mcp \
  --header "Authorization: Bearer sk-bf-..."
```

- The key's MCP tool permissions decide which tools the client sees.
- On `/v1/chat/completions`, tool calls are returned to the caller and run only through an explicit `POST /v1/mcp/tool/execute`, unless Agent Mode auto-execution is configured.

### 9. Route coding agents through Bifrost

**Claude Code** (Anthropic-compatible route), in `~/.claude/settings.json` or the shell:

```json
{"env": {"ANTHROPIC_BASE_URL": "http://localhost:8080/anthropic", "ANTHROPIC_AUTH_TOKEN": "sk-bf-..."}}
```

**Codex CLI** (Responses API provider), in `~/.codex/config.toml`, with the virtual key exported as `OPENAI_API_KEY`:

```toml
model = "openai/gpt-6.1-sol"
model_provider = "bifrost"

[model_providers.bifrost]
name = "Bifrost"
base_url = "http://localhost:8080/openai/v1"
wire_api = "responses"
env_key = "OPENAI_API_KEY"
requires_openai_auth = false
supports_websockets = false
```

Keep the trailing `/v1` (Codex appends `/responses`), and run `/logout` in Codex first if it is signed in with an OpenAI account.

## Examples

### Example 1: Failover from OpenAI to Anthropic

User: "Our support bot goes down whenever OpenAI rate-limits us. Add a backup."

1. Add `openai` and `anthropic` providers (step 2) and set `"max_retries": 2` in the OpenAI `network_config`.
2. Point the bot's OpenAI client at `http://localhost:8080/openai`.
3. Send `"model": "openai/gpt-6-luna"` with `"fallbacks": ["anthropic/claude-sonnet-5-5"]`.

Result: a 429 rotates to another OpenAI key if one exists, then falls back to Claude. The `x-bifrost-routing-info-provider` and `x-bifrost-fallback-index` response headers and the request log show which provider served it.

### Example 2: Monthly budget per team

User: "Cap the data team at $200 a month and 60 requests per minute."

1. Create a virtual key named `data-team` with `"budgets": [{"max_limit": 200, "reset_duration": "1M"}]` and `"rate_limit": {"request_max_limit": 60, "request_reset_duration": "1m"}`.
2. Check that `enforce_auth_on_inference` is on, so requests without a key are rejected.
3. Give the team the generated `sk-bf-...` value as their API key.

Result: requests over the rate limit return `429`, requests after the budget is spent return `402`, spend is tracked per key in the dashboard, and the budget resets monthly.

## Guidelines

- Prefer `env.` references and a secrets manager for provider keys; never paste real keys into prompts, docs or committed `config.json`.
- Use the `provider/model` form everywhere, so a model change is a one-line config edit.
- Start with a virtual key per application. A new key with no `provider_configs` blocks every request, so allow at least one provider.
- Semantic caching adds an embedding call on every cache miss. Enable it only where prompts actually repeat, and use hash mode for exact repeats.
- OSS Bifrost keeps provider config, budgets and usage in memory on each node and does not sync them. For several OSS nodes, share one `config.json` with `"config_store": {"enabled": false}` (multi-node with a shared Postgres store is not supported); real-time state sync across nodes is an Enterprise feature.
- These steps were checked on Bifrost 2.9.1. Read the [2.0 migration guide](https://docs.getbifrost.ai/migration-guides/v2.0.0) before upgrading a 1.x gateway.

### Common pitfalls

- **Nothing is cached:** the request has no `x-bf-cache-key` header and no `default_cache_key` is configured.
- **`403` with a virtual key:** the key's `provider_configs` do not allow that provider or model, the key is inactive or expired, or the requested MCP tool is blocked for that key.
- **Codex requests fail:** the provider `base_url` is missing the trailing `/v1` (Codex appends `/responses` to it).
- **All models rejected on a key:** the key's `models` list is empty; use `["*"]` or list models explicitly.
- **`403` on `/api/*` or `/metrics`:** no admin account exists yet; add `governance.auth_config` or start with `BIFROST_SETUP_TOKEN`. `401` there means the Basic auth credentials are missing or wrong.
- **Provider added but requests find no key:** the key was sent inside `POST /api/providers`, which drops it.

### Production checklist

Score one point per item before calling a deployment production-ready (8/8 is the target):

- [ ] Image pinned by digest
- [ ] Admin account set and TLS in front of the gateway
- [ ] Provider secrets supplied as `env.` references, not literals
- [ ] Virtual keys enforced on inference, one key per app or team
- [ ] Budgets and rate limits set on every virtual key
- [ ] Fallbacks or retries configured for each critical model
- [ ] Logs, `/metrics` or OTel export wired to existing monitoring
- [ ] Config and log storage persisted (Docker volume, or PostgreSQL for larger setups)

### References

- Repository: https://github.com/maximhq/bifrost
- Gateway setup: https://docs.getbifrost.ai/quickstart/gateway/setting-up
- Retries and fallbacks: https://docs.getbifrost.ai/features/retries-and-fallbacks
- Virtual keys: https://docs.getbifrost.ai/features/governance/virtual-keys
- Semantic caching: https://docs.getbifrost.ai/features/semantic-caching
- MCP gateway: https://docs.getbifrost.ai/mcp/overview
- Coding agents: https://docs.getbifrost.ai/cli-agents/overview
