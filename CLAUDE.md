# Reframe POC: rules for every session

- POC_PLAN.md is the source of truth. Do not change scope; propose plan edits instead.
- Budget is $0. Never suggest adding a payment method or a paid plan.
- No local model inference. Models run on Cloudflare Workers AI, Colab, or HF ZeroGPU only.
- Secrets live in .dev.vars / wrangler secrets. Never print, log, or commit them.
- All model calls go through the provider adapter: inpaint(image, mask, prompt, params) -> {image, cost, timing}.
- Log provider, model, input size, Neurons used, and timings for every call.
- Work one build step at a time. Stop after each step, summarize what changed, and wait for approval.
- Never commit. After each working step, propose a clear commit message; the user commits.
