# Reframe POC Plan ($0 edition)

Status: plan only. No code until approved.
Date: 2026-12-15. Prices, quotas and licenses change often. Anything marked **[verify]** must be checked on the vendor's own page before you rely on it.
Scope: this plan covers the proof of concept only. The full-product plan is `PLAN.md`; this file overrides it wherever they disagree.

**Budget: $0.** Every service in this plan is free, and **no payment method gets added to any account.** That rule is what guarantees $0: a free tier with no card on file fails requests when it runs out; it can't bill you. Paid comparisons (fal, Runware, Replicate, FLUX.1 Fill [pro], Seedream, Ideogram) are moved to a later, optional phase (Section 8).

---

## 0. Assumptions

1. **Remote hosting only.** No model runs on your own machine. Your Mac only runs the browser and `wrangler dev`, the local dev server that forwards each model call to Cloudflare.
2. **One developer, 1–2 weekends of build time.** Because the free allowance is daily, the test runs spread over about 5 days; they run unattended in the evenings.
3. **The POC is not public.** It runs on `localhost` (`wrangler dev`). It's deployed to a free `*.workers.dev` URL only for phone testing, and then only accepts requests that carry a shared token. There is no moderation, so it must stay private (see R5).
4. **Test images** come from Unsplash or Pexels (their licenses cover this use) or from your own photos. Faces appear only with the subject's consent. No minors.
5. **An "edit"** is one model call that returns one result. Users iterate, so expect 2–4 edits for each result they keep.
6. **Working size about 1 MP.** The edit area is about 1024 × 1024 in model pixels; Section 3 gives the exact size rules per provider.
7. **Free accounts only:**
   - Cloudflare on the Workers **Free** plan
   - Hugging Face, which must be older than 30 days to host a ZeroGPU Space **[verify]**; using an existing public Space needs no new account age
   - Google for Colab
   - No PRO plans, credit packs or trials that turn into paid plans
8. **No legal advice.** License notes are an engineer's reading of the license text, not a lawyer's.

---

## 1. Reality check (ranked by severity)

### How free shapes this POC

1. **Cloudflare Workers AI hosts FLUX.2 [klein] 4B (added 2026-01-15) inside the free allowance.** Cloudflare's price list charges 5.37 Neurons per 512 × 512 input tile and 26.05 Neurons per output tile **[verify]**. At 1024 × 1024, with the photo crop and the mask as two inputs: 4 × 26.05 + 8 × 5.37 ≈ **147 Neurons per edit**.
   - **Free capacity:** the 10,000 Neurons a day cover **about 68 edits a day**, resetting at 00:00 UTC.
   - **What it would cost on a paid plan:** $0.011 per 1,000 Neurons ≈ **$0.0016 per edit**. We never pay that. The dashboard's Neuron count still gives us a **measured cost per edit**, because the same model on the same platform would be billed at exactly that rate.
   
   This one free service covers plumbing, cost and latency on the model you would actually ship.
2. **Cost and latency come from one provider only.** Without the paid tier, you get no measured numbers for fal or the others; their list prices stay unverified. **That's acceptable for this POC.** What it has to show is that *one* cheap, commercially licensed path works. If Cloudflare reprices, klein's Apache-2.0 weights can be self-hosted or bought from another host later.
3. **Tier 1 can't sit behind the Worker.** Colab's free tier appears to restrict web UIs and tunnels **[verify the "restricted activities" section of the Colab FAQ]**. ZeroGPU gives free accounts about **3.5 GPU-minutes a day** **[verify]**, and forum reports say each call can be charged the full declared duration (60 s by default), not the time it actually used. Run Tier 1 as an **offline batch** instead (Section 4).
4. **Ad length, not model speed, sets the wait on the ad path.** A rewarded video runs 15–30 s, and klein should finish in a few seconds. Latency only matters (a) on the no-ad path and (b) at p95, if the result is still not ready when the ad ends. Measure that second case directly.
5. **A limit of 5 generations a day per user is good, but ZeroGPU can't be what pays for it.**
   - **The quota belongs to whoever calls the Space.** When the Worker calls a Space with *your* token, every user shares *your* ~3.5 GPU-minutes a day. That's about 3 edits a day **in total**, not per user.
   - **The only way to put the cost on each user** is to make every user sign in to Hugging Face. That's bad UX, and it uses Hugging Face's free tier as your production backend, which its terms may not allow **[verify]**.
   - **So ZeroGPU stays a test tool.** The daily limit is counted against **Cloudflare's 10K Neurons**: about 68 edits a day ÷ 5 ≈ **13 users a day at $0**. That's plenty for a POC with a few testers.
   - **For the business:** 5 a day × 30 days = 150 edits per user per month. At $0.0016 each, that's about **$0.24 per heavy free user per month**, which ads or the pay-as-you-go plan must cover. Pay-as-you-go users get a higher limit later (Section 8).
   - **In the POC:** the Worker enforces 5 a day per IP with a counter in Workers KV. KV's free tier allows 1,000 writes a day **[verify]**. This is the only state the POC keeps: no images, and only a hashed IP with a count.

### Risks, most severe first

| # | Risk | Severity | Why it matters |
|---|---|---|---|
| R1 | **Ads don't cover generation cost at realistic rates** | Critical (business) | A rewarded web ad nets **$0.0005–0.012 per completed view**, mid case about $0.003, after fill rate and ad blockers **[verify]**. Users make 2–4 edits per kept result. At $0.0016 per edit (Cloudflare klein) with **one ad per edit**, the mid case leaves about $0.0014 per edit before fixed costs. That is thin but possible, and one ad per edit is bad UX. At **one ad per 3 edits** you lose money again in the mid case. On hosts priced at $0.01–0.015 per edit, ads lose money in every scenario. The POC can show whether ads are *plausible*; it cannot show they are *sufficient*. Assume you'll need a paid tier. |
| R2 | **Loading-screen ads break ad policy** | Critical (business) | Google's policy bans Google-served ads on screens "without publisher content", including screens used for alerts or navigation. A "your image is generating" screen fits that description, and the penalty is restricted ad serving. The Better Ads Standards also flag countdown prestitials. **The only compliant version is an opt-in rewarded ad:** "Watch a short ad to run this edit," which the user can decline. Web rewarded ads historically required Google Ad Manager, not plain AdSense **[verify]**. The fake ad in the POC must model this opt-in flow, not a forced interstitial. |
| R3 | **klein redraws the whole crop** | High (POC) | klein is an edit model, not a true inpainter. It can shift, rescale or recolor the context by a few pixels. Feathering cannot hide a 2 px shift; it shows up as a double edge. **This, more than the padding question, is the most likely way the seam test fails.** The POC measures it directly (misregistration and spill, Section 3). The free true-mask comparison is Qwen-Image + ControlNet Inpainting, run offline in Tier 1. |
| R4 | **Free incumbents** | High (business) | Apple Clean Up, Google Magic Editor, Samsung, Windows Photos, Adobe and Canva free credits, and ChatGPT/Gemini editing all do this already. Your one technical edge is **pixel-exact output outside the box at full resolution**, so the POC has to prove exactly that. |
| R5 | **Abuse: nudify edits, CSAM, bots draining the quota** | High (legal) | A box plus a prompt is the standard workflow for non-consensual intimate edits. The POC has no moderation, so **it must stay private**. A public endpoint would also lose the day's free Neurons to bots within minutes. That costs no money, but it does block your own testing. |
| R6 | **5 px of padding is far too little** | High (seams), easy to fix | Diffusion models work in a latent grid 8× smaller than the image; FLUX packs it into 16 × 16 px patches. A 5 px pad is **less than one latent cell**, so the model effectively never sees it. It also needs semantic context (horizon, floor texture, lighting direction) on the scale of the box itself. Test 25–100% context. Section 3 has the matrix. |
| R7 | **Free-tier limits set the schedule** | Medium (POC) | About 68 klein edits a day means **about 5 days** of test runs (Section 6). Two limits to plan around:<br>• **Requests fail once the allowance is used up.** The eval page must stop cleanly on that error and resume the next day.<br>• **CPU per request:** Workers Free gives each request **10 ms of CPU** **[verify]**. There's no paid upgrade in this plan, so the Worker must not touch pixels: the browser sends ready-to-use bytes and the Worker passes them straight through. `wrangler dev` doesn't enforce the CPU limit locally, so test that on the deployed Worker. |
| R8 | **Tier 1 tuning may not carry over** | Medium (POC) | Parameters tuned on a quantized model or the base (non-distilled) klein may behave differently on Cloudflare's distilled 4-step klein. **All parameter tuning runs on Cloudflare klein itself.** Tier 1 is used only for the Qwen true-mask comparison. |
| R9 | **Free-tier latency might not match paid** | Medium (POC) | Cloudflare doesn't say whether the free allowance gets different priority **[verify]**. The p95 measured here is a best guess for production, not a guarantee. |
| R10 | **License drift** | Medium | **FLUX.2 [klein] 9B** is non-commercial, even though Cloudflare hosts it right next to the 4B; **never select it.** The **SD 1.5 inpainting** license can't be confirmed: CreativeML OpenRAIL-M would allow commercial use, but RunwayML withdrew the original repository in 2024 and Cloudflare's model page only links to "Terms and License". Use it for **plumbing only**. **InstantX Qwen ControlNet Inpainting:** the official model card says Apache-2.0, while a third-party mirror says "All copyright reserved", so use the official InstantX repository. |
| R11 | **Data handling by free services** | Low for the POC | Cloudflare says it doesn't train on customer data **[verify]**. Test images uploaded to Colab or a ZeroGPU Space pass through Google's or Hugging Face's systems. Use only test-set images there, never other people's photos. |
| R12 | **Cloudflare's beta SD 1.5 is listed at $0.00 per step** | Low | It may not consume Neurons at all. Its cost tells you nothing about the real product. |

---

## 2. Provider and model plan

### 2.1 Per tier

| | **Tier 0: plumbing** | **Tier 0+: Cloudflare klein (default; supplies the cost and latency numbers)** | **Tier 1: true-mask comparison (offline)** |
|---|---|---|---|
| Service | Cloudflare Workers AI (Free) | Cloudflare Workers AI (Free) | **Colab free T4**, or the public **InstantX Qwen ControlNet Inpainting ZeroGPU Space** |
| Model | `@cf/runwayml/stable-diffusion-v1-5-inpainting` (true mask, 512 px, ≤ 20 steps) | `@cf/black-forest-labs/flux-2-klein-4b` (distilled, 4 steps) | Qwen-Image + InstantX ControlNet Inpainting |
| Backup | SD 1.5 img2img on Cloudflare | **klein 4B distilled on Colab free** (fits a T4 **[verify]**), or a public klein ZeroGPU Space **[verify one exists]**, with the mask sent as a reference image. This is for quality only: it gives no cost or latency numbers. | If Qwen won't run within half a day, **drop it**. klein then has no true-mask comparison, and R3 is judged on misregistration numbers alone. |
| Cost / edit | $0 (listed at $0.00 per step in beta) **[verify]**. Read Neurons used from the dashboard after 10 calls. | **$0 actual.** ≈ 147 Neurons, about 68 edits a day free. Would cost ≈ $0.0016 on a paid plan. | $0 |
| Latency (estimate) | 3–10 s | 2–8 s total; cold start unknown, so measure it | Not measured. Colab: session start in minutes, then minutes per image. ZeroGPU: queue of 0–120 s plus model load. |
| License | **Unconfirmed**, so plumbing only | Apache-2.0 (4B) ✅ | Qwen-Image Apache-2.0 ✅; InstantX ControlNet Apache-2.0 per the official card ✅ **[verify]** |
| Setup effort | 1–2 h | 1–2 h; the mask-input check comes first | Half a day or more, may fail |
| Watch for | Requests failing once Neurons run out; 512 px only; quality useless for judging | Edit-model **misregistration**; mask not accepted as a reference image; Neuron-tile rounding; repricing | Out-of-memory on a T4 (20B model needs quantization/offload); Colab disconnects; ZeroGPU charging 60 s per call (about 3 images a day free) |

### 2.2 Budget

| Item | Cost | Guard |
|---|---|---|
| Cloudflare Workers AI + Worker + `*.workers.dev` URL | **$0** | Stay on the Free plan, **no card on file**. Requests fail past 10K Neurons; nothing is billed. |
| Hugging Face (ZeroGPU Space use) | **$0** | No PRO plan, no credit packs. |
| Google Colab | **$0** | Free tier only, no Colab Pro, no pay-as-you-go compute units. |
| Workers KV (daily limit counter) | **$0** | Free tier: 1,000 writes a day **[verify]**; we need about 1 per edit. |
| Domain | **$0** | Use `*.workers.dev`. |
| fal, Runware, Replicate, Fill [pro], Seedream, Ideogram | **$0, not used** | Deferred (Section 8). |
| **Total** | **$0** | |

**Free-allowance budget (Cloudflare klein, about 68 edits a day):**

| Run | klein calls |
|---|---|
| Spike + debugging | ~20 |
| Tuning Stages A–C (13 configs × 12 images) | 156 |
| Final scoring: 48 tasks × 1 seed | 48 |
| Latency windows: 3 time windows × 20 calls | 60 |
| **Total** | **≈ 284 calls ≈ 4–5 days of allowance** |

---

## 3. Pipeline spec

Coordinates are integer pixels in the **EXIF-oriented original**. Selection `S = (x, y, w, h)`, `L = max(w, h)`. **All image processing runs in the browser** (canvas). There is one implementation, it never hits the Worker CPU limit, and the full-resolution original never leaves the device.

1. **Box.** The user drags a rectangle, which is clamped to the image. Minimum 16 × 16 px.
2. **Context crop.** Margin `m = clamp(round(c × L), 32, 768)`, where `c` is the **context ratio under test**. Expand S by m on every side to get crop C. If C crosses an image edge, **shift it inward** (don't shrink it), so the box is never cut. If C is larger than the image on an axis, clamp it to the image.
3. **Mask.** In crop coordinates: white = S dilated by **d**, black elsewhere. Binary, with no soft edges, because models downsample the mask and soft latent masks look muddy. Rule: **d ≥ f** (the feather width), so the feather band always falls inside content the model regenerated. Blending generated pixels against "kept" pixels that an edit model may have shifted makes seams.
4. **Resize to model size.** Scale C to fit the provider's size rule below. Area filter when shrinking, Lanczos (or the browser's high-quality setting) when enlarging. Small crops get **upscaled** so the model works at its native resolution. Pad to the size multiple with **reflected** pixels, not stretching, and record the padding. Encode in the format the provider expects (base64 or bytes) **in the browser**, so the Worker does no CPU work on images.
5. **Model call** through the adapter (Section 4). The prompt is optional; when it's empty, use the fixed prompt "remove the object, fill naturally with the surrounding background".
6. **Resize back.** Remove the padding. If the output's size or aspect doesn't match, resize it to the input size and **log it as a mismatch**. Scale to C's original pixel size.
7. **Quality checks (logged, not enforced, in the POC):**
   - **Misregistration:** phase correlation between the original and the output on the **ring** (crop pixels outside the dilated mask). Values > 2 px mean the edit-model problem (R3).
   - **Spill:** median ΔE00 in the ring. Values > 4 mean the model changed the context.
8. **Colour match (toggle under test).** Using the ring statistics in Lab, shift the generated region's mean and standard deviation to match the original's, clamped to ±10 L and ±8 a/b.
9. **Feathered paste-back.** Alpha = 1 inside S, falling smoothly (smoothstep on the distance to S) to 0 at S + f. **Everything outside S + f keeps the original pixels exactly.** Draw it onto the full-resolution canvas at C's position.
10. **Export.** PNG (lossless) by default; JPEG 0.95 optional. Keep a one-step undo.

### Parameters to test (staged, all on Cloudflare klein)

| Stage | Variable | Values | Held fixed | Runs |
|---|---|---|---|---|
| A | Context ratio `c` | **5 px fixed (your baseline)**, 0.25, 0.5, 1.0 | f = 16, d = 16, colour off | 4 |
| B | Feather `f` (original px) | 0 (hard edge), 8, 16, 32, **relative: clamp(0.04 × L, 8, 64)** | best `c` | 5 |
| C | Dilation `d` / colour match | d ∈ {f, f + 16 model px} × colour {off, on} | best c, f | 4 |

That's 13 configs × a 12-image subset × 1 fixed seed = **156 calls**, about 2.3 days of free allowance.
- **Prior:** I expect **c = 0.5, relative feather, d = f + 16, colour on** to win.
- **Why a relative feather is in the test:** your proposed 8–16 px feather is fine for small boxes but too narrow for boxes larger than about 400 px. Stage B includes a feather that scales with the box for that reason.
- **Cheaper re-runs:** the paste-back parameters f and colour don't need new model calls. Cache each model output by (image, c, d) and re-composite. That cuts Stage B to **0 new calls**, and Stage C's colour toggle too, so the real total is about **4 × 12 + 1 × 12 = 60 calls**.

### Provider differences the adapter must normalize

| | Cloudflare SD 1.5 inpaint | Cloudflare klein 4B | Qwen + ControlNet (Tier 1, offline) | Colab klein (backup) |
|---|---|---|---|---|
| Working size | 512 × 512 (multiple of 64) | **Multiples of 512.** Billed per 512² tile, so 1000 px costs the same as 1024. Use 1024 × 1024 or 1024 × 512·k. | Multiple of 16 **[verify]**, about 1 MP | Multiple of 16, about 1 MP |
| Mask | Real mask parameter (white = edit) | **No documented mask parameter.** Send the mask as reference image 2 with the instruction "Edit only the white region of image 2 in image 1: {prompt}. Keep everything else identical, same framing." **Never draw a box on the photo**; models paint it back in. | Real mask (ControlNet input) | Same as Cloudflare klein |
| Input format | Byte arrays in JSON | Multipart / reference images **[verify]** | Files from the exported folder | Files from the exported folder |
| Output | PNG bytes | Image bytes / base64 | Files | Files |
| Cost known from | Dashboard Neurons (may be 0 in beta) | Tile formula, checked against dashboard Neurons | n/a | n/a |

---

## 4. Architecture

**Stack:**
- One static page: `index.html` plus one JS module, no framework.
- One Cloudflare Worker (Free plan) with a single endpoint, `POST /api/inpaint`.
- **No database, no storage.** Logs are downloaded as a CSV from the browser.
- Start everything with `wrangler dev` (locally, the AI binding still calls Cloudflare and counts against the free Neurons).

**Worker responsibilities:**
1. **Auth:** a `POC_TOKEN` header that must match a secret.
2. **Validation:**
   - type checked by magic bytes: PNG, JPEG or WebP
   - size ≤ 4 MB
   - dimensions 64–2048 px per side, read from the image header without decoding
   - prompt ≤ 300 characters
3. **Rate limits:**
   - **Burst:** 10 requests per minute per IP, using Cloudflare's rate-limiting binding **[verify it's on the free plan; if it isn't, the token alone is enough for a private POC]**.
   - **Daily limit:** **5 generations per IP per UTC day.** The KV key is `sha256(ip + day)` and holds a count, expiring after 48 h. Over the limit, the Worker returns `DAILY_LIMIT`, and the UI says "5 free edits a day; more coming with pay-as-you-go."
   - **Known limits of this counter:** KV is eventually consistent, so two requests at the same moment can both slip through, and IPs are shared or changeable. Upgrade to a Durable Object counter and per-account limits when accounts exist.
   - **Eval-page exemption:** the eval page bypasses the daily limit with a separate `EVAL_TOKEN`. The Cloudflare Neuron cap still applies to it.
4. **Adapter call.** The provider comes from the `PROVIDER` environment variable. A `provider` override in the request is honoured only in `wrangler dev`, for the eval page.
5. **Quota handling:** a quota-exceeded error is turned into a clear `QUOTA_EXHAUSTED` response, so the eval page can stop and resume.
6. **Response:** the image plus a metrics JSON. **No writes to KV/R2**; image bytes exist only in memory for the length of the request.

**Adapter interface (JS, in the Worker):**
```
inpaint({ image, mask, prompt, seed, width, height }) →
  { image, provider, model, inW, inH, outW, outH, neurons, costUsdEquiv, coldStartMs, genMs, providerMs }
```
- **Adapters in the POC:** `cf-sd15`, `cf-klein`, and `debug`, which fills the mask with solid red to catch off-by-one errors.
- **Each adapter** is one file of about 30–60 lines. It declares its size rule (`fitSize(w, h) → {w, h, pad}`), its mask mode (`mask` | `reference` | `none`) and its Neuron formula.
- **Later providers** (fal and the others) plug into the same interface when the paid phase happens.
- **Switching providers** means changing `PROVIDER`, not code.

**Tier 1 is offline**, so the Worker doesn't proxy it:
1. The eval page's "**export inputs**" mode downloads every resized crop + mask + prompt the browser pipeline produced.
2. A Colab notebook runs the model over that folder and writes the outputs. A ZeroGPU Space is used through its web page, one image at a time.
3. The eval page's "**import outputs**" mode composites them with the same browser code.

One pipeline implementation, no tunnels, no ToS problem.

**Metrics logged on every call** (CSV row, built in the browser):
- `provider`, `model`, `config_id`, `image_id`, `task`
- `in_wh`, `out_wh`, `size_mismatch`
- `neurons` and `cost_usd_equiv` (Neurons × $0.011/1000; reconciled with the dashboard's daily total)
- `cold_start_ms`: Cloudflare doesn't report cold starts, so the first call after ≥ 10 min idle is flagged `cold=1`
- `gen_ms` (the Worker's wall-clock time around the AI call)
- `worker_ms`, `total_ms` (from click to composite drawn)
- `ad_len_s`, `ready_before_ad_end`
- `misreg_px`, `spill_de`, `seam_de`

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser (index.html)
    participant A as Fake ad overlay
    participant W as Cloudflare Worker (Free) /api/inpaint
    participant P as Provider adapter
    participant M as Workers AI (klein 4B / SD 1.5)

    U->>B: Upload photo (stays in browser)
    U->>B: Draw box, optional prompt
    U->>B: "Watch a short ad to run this edit" (opt-in)
    B->>B: Context crop, mask, resize to provider size, pad, encode
    par Ad runs while model works
        B->>A: Show placeholder ad (0 / 15 / 30 s countdown)
    and
        B->>W: POST crop + mask + prompt (token header)
        W->>W: Check token, rate limit, magic bytes, size, dims
        W->>P: inpaint({image, mask, prompt, seed})
        P->>M: Mask param (SD 1.5) or reference image 2 (klein)
        M-->>P: Result image (or quota error)
        P-->>W: image + neurons + timings
        W-->>B: image + metrics (nothing stored)
    end
    B->>B: Unpad, resize back, misreg/spill check, colour match
    B->>B: Feathered paste of S+f onto full-res original
    A-->>B: Ad ends (log ready_before_ad_end)
    B->>U: Show result, before/after toggle, export PNG
    B->>B: Append metrics row to CSV log
```

---

## 5. Test plan

### 5.1 Test set: 24 images, 48 tasks

| Category | Images | Stresses |
|---|---|---|
| Faces (consented; edits **next to** faces, e.g. remove a cup by the cheek) | 4 | Identity drift and spill onto faces |
| Hands | 3 | Finger structure crossing the seam |
| Text and signage | 4 | Letters cut by the box edge |
| Textures (grass, brick, fabric, water) | 4 | Repeating patterns lining up across the seam |
| Hard lighting edges (cast shadows, reflections, glass, sunset gradient) | 4 | Lighting from outside the crop |
| Busy backgrounds (market, foliage, crowd without faces) | 3 | Clutter, perspective |
| Flat areas and gradients (sky, studio wall), plus one noisy low-light shot | 2 | Banding, colour steps, grain |

- **Box sizes:** each image gets one box: 8 small (< 5% of the image area), 8 medium (5–20%), 8 large (> 20%).
- **Two tasks per image:** **remove** (no prompt) and **replace** (a short prompt). Together that's 48 tasks.
- **Freeze the inputs:** keep the boxes and prompts in `testset/boxes.json` so every run uses the same inputs.
- **Tuning subset:** 12 images covering every category, used in Stages A–C.

### 5.2 Rubric

| Metric | How | Scale | Source |
|---|---|---|---|
| **Seam score** (primary) | Blind rating at 100% zoom, results shown in random order without config labels: 1 = obvious seam; 3 = visible if you look for it; 5 = can't find the edit. You plus 1–2 friends. | 1–5, report the **% of tasks scoring ≥ 4** | Cloudflare klein (tuning + final); Qwen subset for comparison |
| **Find-the-patch** | A rater gets 10 s per image to click where the edit is; a miss counts as a pass | % missed | Final run |
| **Baseline A/B** | Best config vs. the 5 px baseline, side by side, "which looks more natural?" | % preferring the best config | Stage A |
| Misregistration / spill / seam ΔE | Automatic (Section 3, step 7); seam ΔE measured ±4 px around the feather band | px / ΔE00 | Every run |
| **Prompt adherence** | Blind rating, replace tasks only: 1 = ignored the prompt; 5 = exactly what was asked | 1–5 mean | Cloudflare klein final run |
| **Cost per edit** | **Neurons per call** from the Cloudflare dashboard's daily total ÷ calls that day (count failed calls too), × $0.011/1000 for the would-be price | Neurons and $ equivalent | **Cloudflare klein only** |
| **Latency** | `total_ms` p50/p95; cold starts reported separately. Three time windows: US day, US night, EU day; 20 calls each. | s | **Cloudflare klein only. Never Tier 1.** |
| Ready before ad ends | % of edits where the result arrived before a 15 s fake ad finished | % | Cloudflare klein |
| Reliability | Errors, timeouts, size mismatches and safety blocks per 100 calls | % | All |

SD 1.5 (Tier 0) is never scored. It only proves the pipeline.

---

## 6. Build steps (two weekends of build time; test runs spread over about 5 days)

**Weekend 1: plumbing and the klein spike**
1. Create a Cloudflare account on the Free plan, **with no card**, and a Worker with the AI binding; start `wrangler dev`. Write the `POC_TOKEN` secret to `.dev.vars`, which `.gitignore` excludes. (1 h)
2. **Spike, which decides the plan:** call Cloudflare klein 4B with crop + mask as two reference images. Record: does it accept two inputs, is the output the same size, how many Neurons does it show in the dashboard, and how long does it take? If the mask can't be passed, test klein on Colab the same way. If neither respects the mask, R3 is the main risk and the Qwen comparison becomes mandatory. (1–2 h)
3. Write `index.html`: upload with EXIF orientation, a canvas box tool, a prompt box, a before/after toggle, PNG export. (3–4 h)
4. Pipeline steps 2–6 and 9 in the browser, with the parameters read from a config object. Test with the `debug` provider, then SD 1.5 inpainting, until paste-back lines up pixel-for-pixel. (3–4 h)
5. Worker: token check, validation, burst limit, the 5-a-day KV counter with the `EVAL_TOKEN` exemption, `QUOTA_EXHAUSTED` handling, adapters for `cf-sd15`, `cf-klein` and `debug`. The metrics response plus the CSV log. (2–3 h)
6. Fake ad overlay: an opt-in button and a countdown (0 / 15 / 30 s), running in parallel with the request, logging `ready_before_ad_end`. (1 h)

**Weekday evenings: unattended runs within the daily allowance**

7. Build the test set and `boxes.json`. Write `eval.html`: it runs the pipeline over the set for each config, caches the model outputs, re-composites the paste-back variants without new calls, stops on `QUOTA_EXHAUSTED` and resumes the next day. It saves composites and the CSV, and has export and import modes for Tier 1. (3–4 h)
8. Run the tuning stages (about 60 calls with caching): one day of allowance.

**Weekend 2: rating, comparison and measurement**

9. Blind ratings for Stages A–C; pick the default config. (half a day including rating time)
10. Tier 1 comparison: run Qwen + ControlNet Inpainting on the 12-image subset at the winning config, on Colab free or the ZeroGPU Space. **Spend at most half a day**; if it won't run, drop it. (≤ half a day)
11. Final scoring run on all 48 tasks (one day of allowance). Latency windows: 20 calls each at three times of day, spread over 1–2 days.
12. Reconcile Neurons with the dashboard. Fill in the Section 7 table and write `POC_RESULTS.md`. (2 h)

---

## 7. Go / no-go

All numbers apply to **Cloudflare klein 4B at the chosen default config**, on the full 48 tasks.

| Gate | Go | Grey zone | No-go |
|---|---|---|---|
| Seam score: % of tasks rated ≥ 4/5 | **≥ 70%** | 50–70% | < 50% |
| Find-the-patch miss rate | **≥ 50%** | 35–50% | < 35% |
| Best config vs. 5 px baseline | Preferred in **≥ 75%** of pairs | | |
| Misregistration > 2 px | **< 10%** of tasks | 10–25% | > 25% (klein can't be used for paste-back) |
| Prompt adherence (replace tasks) | **≥ 3.5** mean | 3.0–3.5 | < 3.0 |
| Cost per edit (measured Neurons × list price) | **≤ $0.003** (≤ ~270 Neurons): ads plausible at 1 ad per 1–2 edits | $0.003–0.015 (works only with a paid tier) | > $0.015 |
| Latency, `total_ms` | **p50 ≤ 6 s, p95 ≤ 15 s**; cold start p95 ≤ 20 s | p95 15–30 s (only workable behind an ad) | p95 > 30 s |
| Ready before a 15 s ad ends | **≥ 95%** | 85–95% | < 85% |
| Errors / safety false blocks | **< 3%** | 3–8% | > 8% |

**If a gate is missed:**
- **Seams fail with high misregistration:**
  - If Qwen did better in Tier 1, the next step is a true-mask model. That needs the paid phase (Section 8) or self-hosting, so it's the first thing worth spending money on.
  - Free alternative first: align the output by the measured shift when it's ≤ 4 px.
- **Seams fail with low misregistration:** widen the feather and context, turn colour matching on, then add grain matching (estimate the noise in the ring and add it to the patch). That's free and next in line, not in the POC.
- **Hard categories only (text, hands, faces):** accept them as known weaknesses. Block faces at launch anyway (R5).
- **Cost:** smaller working sizes, checking that the Neuron tile rounding actually drops. If the default only passes above $0.015, **the ad-supported model is dead**: plan paid credits from day one.
- **Latency:** shrink the working size, and make the ad the default path instead of trying to beat its length.

**When to spend the first money, and when to apply for credits:**
- **Apply first, then pay.** After the POC passes the seam and cost gates, apply for Runware's startup credits; they require a live site and a company-domain email. Re-check fal's startup program at the same time.
- **If credits don't come through,** the paid comparison in Section 8 is the first spend (≤ $20, prepaid only).
- **Don't apply before you have POC numbers.** You get one shot at a first impression.

---

## 8. Deliberately deferred

| Item | Becomes necessary when |
|---|---|
| **Paid provider comparison** (fal prepaid: klein, Seedream, Ideogram, Fill [pro] as the quality ceiling; ≤ $20, no auto-reload. Runware needs a $20 minimum, so wait for its credits.) | After go, to get a second-source price and latency, **or** when klein fails the seam gate and you need a hosted true-mask model |
| **Pay-as-you-go plan** (higher daily limit, credits) plus per-account limits (Durable Object, not KV) | When the free 5 a day is live for real users and accounts exist. Price it from the measured cost per edit. |
| **Workers Paid ($5/mo)** | When the 10 ms CPU limit or about 68 edits a day blocks real users |
| **Moderation**: prompt filter, NSFW and minor classifier on input and output, a face-overlap block for prompted edits | **Before any public URL**, beta included. Not optional. |
| Real ads (Ad Manager rewarded, a TCF consent banner, a Do-Not-Sell link) | First public beta with ads; needs Ad Manager eligibility **[verify]** |
| Accounts, credits, payments | When go/no-go says ads alone don't cover cost, which is likely; build them before launch |
| A database (jobs, quotas, abuse strikes) | When per-user limits or credits exist |
| A global spend circuit breaker (KV/Durable Object counter) | The moment any paid provider or plan is added |
| Provider fallback and routing, circuit breakers | When you run more than one production provider, or need uptime |
| Grain matching, Poisson blending, 2× super-resolution of large patches | If the seam score is in the grey zone, or large boxes look soft |
| Full-resolution tiling for photos over 16 MP and iOS canvas limits | Mobile beta |
| A LaMa no-prompt removal lane (near-zero cost) | When the cost gate is close and "remove" is most of the traffic |
| AI-edit marking (IPTC DigitalSourceType, C2PA), EU AI Act Art. 50 | Before EU launch, legally due 2026-08-02 **[verify grace period]** |
| Takedown process (TAKE IT DOWN Act), NCMEC reporting, privacy policy, DPAs | Before public launch |
| A custom domain, monitoring and alerting | First real users |
| Mobile UX polish, a framework, a build pipeline | After go |

---

## Sources (checked 2026-12-15; re-check before relying on them)
- Cloudflare Workers AI pricing and free allowance: https://developers.cloudflare.com/workers-ai/platform/pricing/
- Cloudflare FLUX.2 klein 4B: https://developers.cloudflare.com/workers-ai/models/flux-2-klein-4b/ and changelog https://developers.cloudflare.com/changelog/2026-01-15-flux-2-klein-4b-workers-ai
- Cloudflare SD 1.5 inpainting (beta, $0.00 per step): https://developers.cloudflare.com/workers-ai/models/stable-diffusion-v1-5-inpainting
- InstantX Qwen-Image ControlNet Inpainting (model + Space): https://huggingface.co/InstantX/Qwen-Image-ControlNet-Inpainting, https://huggingface.co/spaces/InstantX/Qwen-Image-ControlNet-Inpainting
- ZeroGPU quotas: https://huggingface.co/docs/hub/spaces-zerogpu
- Colab FAQ (restricted activities): https://research.google.com/colaboratory/faq.html
- Google policy on ads on screens without publisher content: https://support.google.com/publisherpolicies/answer/11112688
- Later phase only: fal klein https://fal.ai/models/fal-ai/flux-2/klein/4b/edit/llms.txt, fal prepaid billing https://fal.ai/docs/documentation/model-apis/pricing, Runware $20 minimum https://help.runware.ai/why-is-the-minimum-top-up-amount-20
