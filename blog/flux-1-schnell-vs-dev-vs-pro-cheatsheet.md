# FLUX.1 Schnell vs Dev vs Pro: Picking a Variant

The FLUX.1 family splits cleanly across **speed**, **licensing**, and **visual ceiling**. Keep this table handy before wiring a variant into a product pipeline.

## Variant Summary

| Variant | Step Count / Speed | Access & License | Best Use Case |
| :--- | :--- | :--- | :--- |
| **FLUX.1 [schnell]** | Very fast (1–4 steps) | Open weights (Apache 2.0) | Real-time previews, high-volume drafts, commercial self-hosting |
| **FLUX.1 [dev]** | Medium (~20–50 steps) | Open weights (non-commercial) | Local research, LoRA fine-tuning, workflow testing |
| **FLUX.1 [pro]** | API-hosted | Commercial API | Highest final visual fidelity without managing GPUs |

## Pre-Production Checklist

- [ ] Verify license compatibility **before** building commercial features on `[dev]` weights.
- [ ] Use `[schnell]` for fast prompt/layout iteration, then re-render winners on `[pro]` (or a licensed tier) if needed.
- [ ] Fix random seeds when A/B testing prompt phrasing so changes stay comparable.

For the architecture details and full comparison, visit [FLUX.1 Schnell vs Dev vs Pro on WorkByte.AI](https://workbyteai.com/flux-1-schnell-vs-dev-vs-pro-architecture-51/).
