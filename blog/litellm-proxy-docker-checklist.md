# LiteLLM Proxy with Docker: Production Checklist

Running a unified gateway in front of multiple model providers saves teams from rewriting SDK code every time a model deprecates or a provider throttles. Below is a concise rollout checklist for deploying LiteLLM Proxy in Docker.

## Why Put a Proxy in Front of LLM Calls

- **Single OpenAI-compatible endpoint** across hosted and self-hosted models.
- **Centralized keys & budgets**: developers hold virtual keys instead of raw provider secrets.
- **Automatic fallbacks**: route around rate limits or regional outages without app restarts.

## Minimal Rollout Checklist

- [ ] Store upstream API keys and `LITELLM_MASTER_KEY` in environment secrets—never commit them to `config.yaml`.
- [ ] Back the proxy with **PostgreSQL** if you need persistent virtual keys, spend tracking, or team quotas.
- [ ] Add **Redis** when running multiple proxy replicas for shared rate limiting and optional response caching.
- [ ] Configure explicit **model fallback groups** and sensible request timeouts per upstream provider.
- [ ] Put TLS termination (Caddy/Nginx/Cloudflare) in front of the container and restrict admin endpoints to internal networks.

## Common Operational Mistakes

1. Running SQLite or in-memory state in production and losing spend logs on container recreate.
2. Leaving default health-check endpoints exposed publicly without auth rules.
3. Forgetting to cap max tokens or retries, which can amplify spend during an upstream incident.

For step-by-step Docker Compose configuration and routing examples, check the [LiteLLM Proxy Docker deployment guide on WorkByte.AI](https://workbyteai.com/litellm-proxy-docker-deployment-guide-2026/).
