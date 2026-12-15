# Reframe: Plan

Status: planning only. No application code yet.
Date: 2026-12-15. Every price and policy below needs re-checking before you commit money. Each one is marked **[verify]** and given as a range.

---

## 0. Assumptions

If any of these is wrong, the numbers change. Section 10 lists the ones you need to decide.

1. **Team:** 1–2 engineers. Founder time is not counted as a cost in the break-even tables.
2. **Platform:** a mobile-responsive website only. No native apps for the first 6 months.
3. **Audience:** consumers, worldwide. About 30–40% of traffic comes from tier-1 ad markets (US, UK, CA, AU, DE, Nordics). Search-driven tool sites usually skew toward lower-paying ad markets.
4. **Legal base:** a US legal entity (an LLC or similar) serving users in the US and EU/UK.
5. **What counts as a "generation":** one request that returns one result image. Users usually need 2–4 tries to get a result they keep.
6. **Usage:** an average active user makes about 8 generations a month. Paying users make far more.
7. **Starting point:** no existing infrastructure, so managed or serverless services are preferred.
8. **Prices:** ranges come from public price lists as of mid-2026. GPU, API and ad rates move every quarter.
9. **No legal advice:** anything about law (EU AI Act, TAKE IT DOWN Act, BIPA, GDPR, NCMEC reporting) needs a lawyer's review before launch.

---

## 1. Reality check: top risks, ranked by severity

### R1. Free tools already do this (business risk: **critical**)
These products already offer region edits, mostly free:
- Apple **Clean Up**: free and on-device.
- Google Photos **Magic Eraser / Magic Editor**: free on most Android phones.
- Samsung **Generative Edit**.
- Windows Photos **Generative Erase**.
- **Adobe Express / Photoshop Generative Fill**: free monthly credits.
- **Canva Magic Edit**.
- **ChatGPT and Gemini** image editing: free tiers with natural-language edits.

There are also dozens of free "remove object from photo" websites fighting over the same SEO keywords. A generic Reframe has no moat and no obvious way to get users.

**What is actually defensible:**
- **Pixel-exact output outside the box at full resolution.** Chat-based editors re-render the whole image, often at lower resolution, and change faces and text. You return a patch and leave every other original pixel alone.
- **A niche with real willingness to pay**, such as e-commerce product photos, real-estate listings, or batch edits for sellers.

Pick a niche before you spend on SEO (Section 10, Q1).

### R2. Ads cannot pay for generations (business risk: **critical**)
Figures are per generation **[verify all]**:

| | Low | Mid | High |
|---|---|---|---|
| Display ad on the editor page (one impression, global traffic mix) | $0.0002 | $0.001 | $0.003 |
| Rewarded web ad, completed view, after fill rate (30–80%) and ad blockers (~15–35%) | $0.0005 | $0.003 | $0.012 |
| Model cost: hosted premium (FLUX Fill pro class) | $0.04 | $0.05 | $0.06 |
| Model cost: hosted cheap (gpt-image-1-mini / Gemini Flash Image class) | $0.01 | $0.02 | $0.04 |
| Model cost: self-hosted SDXL inpaint, serverless GPU, real utilization | $0.004 | $0.008 | $0.015 |
| Model cost: LaMa object removal (no prompt), self-hosted | $0.0002 | $0.0005 | $0.001 |

What follows from these numbers:
- On a hosted premium model, ads lose **5–100×** on every generation. More traffic makes the loss bigger.
- On a self-hosted diffusion model, one rewarded ad per generation **roughly** breaks even, but only with tier-1 traffic.
- Ads only cover cost for **no-prompt object removal (LaMa)**. That is also the feature users want most.

Ads alone produce a **negative margin per generation** in the mid case at any volume (Section 2). Paid credits or a subscription are required from day one.

### R3. Your planned ad placement breaks policy (business risk: **critical**, ends the ad account)
"Show an ad on the screen while the image generates" means an ad on a screen with no publisher content. **[verify current wording]** That breaks two sets of rules:
- **AdSense / Ad Manager policy** bans Google-served ads on screens "without publisher content or with low-value content." Google's examples include screens used for alerts, navigation or other behavioral purposes. A "your image is generating…" overlay is exactly that kind of screen.
- **The Better Ads Standards** list "prestitial ads with countdown" as unacceptable. Chrome's ad filter can block all ads on a site that keeps violating them.

**The compliant alternatives:**
- **(a) An opt-in rewarded ad.** The user chooses "Watch a short ad to get 3 generations." It runs through Google Ad Manager's rewarded ad format for the web (GPT `rewarded` slot). It can also go through Google's **Offerwall** where available. The reward is explicit, the user can decline, and Google renders the ad. **[verify]** whether your account tier can use web rewarded ads; it has historically required Ad Manager, not plain AdSense.
- **(b) Ordinary display units next to real content.** That means the editor and the user's own image, never covering the canvas and never on the loading state.

Second-order risks:
- AdSense often rejects tool sites as "low-value content" until you add real written content.
- You are responsible for what sits next to your ads. An unmoderated NSFW upload rendered on an ad-bearing page is a policy violation, so ads must not render until the upload has passed moderation.

### R4. Non-consensual intimate edits ("nudify") and CSAM (legal and ethical risk: **critical**)
A box over a clothed body plus a prompt is the standard nudify workflow. This is the risk that can get you sued, delisted, de-platformed by your model provider and payment processor, and in the worst case criminally exposed.

Relevant law **[legal review required]**:
- **US TAKE IT DOWN Act (2025):** criminalizes publishing non-consensual intimate imagery, including AI-generated imagery. It requires a 48-hour takedown process on covered platforms, with compliance due around May 2026.
- **18 U.S.C. §2258A:** mandatory reports to NCMEC on actual knowledge of CSAM. The **REPORT Act (2024)** extends evidence preservation to 1 year.
- **EU AI Act Art. 50:** machine-readable marking of AI-generated or edited images from 2026-08-02. A proposed omnibus may add a grace period **[verify]**.
- **UK Online Safety Act.**
- US state deepfake laws.

Mitigations are in Section 6. The two most important:
- Prompted (diffusion) generation requires a verified account.
- Prompted edits that overlap a detected person are blocked at launch.

### R5. Bots burning your model budget (security and cost risk: **high**)
An anonymous, free GPU endpoint gets scraped and used as a free inpainting API within days of being found.

Rewarded web ads have **no server-side verification** (unlike AdMob's SSV), and the "granted" event fires in the browser **[verify whether web SSV now exists]**. So "watched an ad" is a claim a script can fake.

Defenses:
- Per-identity and global spend caps.
- Turnstile.
- An account required for expensive paths.
- A hard daily spend circuit breaker.

### R6. Ad fraud getting the ad account banned (revenue risk: **high**)
Bots that trigger ad views count as invalid traffic, and Google can ban the whole publisher account and claw back earnings.

Rules:
- Never reward clicks.
- Never use words like "click an ad to support us."
- Cap rewarded views per user per day.
- Keep ad slots off bot-heavy flows.

### R6b. Twelve 30-second ads per kept image (product risk: **high**)
Users iterate 2–4 times per image. One ad per generation means 2–4 ads for each result they keep, and that kills retention.

Recommendation: **one rewarded ad unlocks 3 generations**, and cheap removal never needs an ad.

### R7. 5–8 px of padding is far too little (technical risk: **high**, but easy to fix)
- **Latent resolution.** Diffusion models (SD/SDXL/FLUX) run in a latent space downsampled **8×**; FLUX patchifies again, so effectively 16×. A 5 px pad is smaller than **one latent cell**, so the model never sees it as context. It gets quantized away.
- **Semantic context.** The model needs to see what surrounds the hole (the horizon line, the floor texture, the lighting direction) to fill it believably. That means context on the order of the selection's own size, not a few pixels.
- **What 5 px produces:** visible seams, mismatched lighting, and texture that "floats."

**Recommendation:**
- Context margin of about **0.5× the selection's longest side on each side**, clamped to 64–768 px. The crop is then about 2× the selection.
- Model mask dilated past the selection by at least 2 latent cells.
- Feathered composite band of 8–64 px.
- Color and noise matching.

Full spec in Section 5.

### R8. Ad blockers (revenue risk: **medium-high**)
Expect about **25–40%** of desktop users and **10–20%** of mobile users to block ads in a tech-curious audience **[measure your own with a bait element]**. A blocked rewarded ad means no reward, so those users have to fall back to the free daily quota or pay.

Do not build an anti-adblock wall at launch. Google's "ad blocking recovery" message in Privacy & messaging is allowed, if you want one later.

### R9. Latency and cold starts (performance risk: **medium**)
| Path | Warm generation | Cold start |
|---|---|---|
| Hosted APIs | 5–15 s (gpt-image class: 15–40 s) | none |
| Serverless self-hosted GPUs | 3–10 s | 15–60 s (loading weights) |
| Rewarded video ad | 15–30 s | — |

Ironically, the rewarded video covers the generation wait. But the free path with no ad has to be fast on its own: removal p95 < 5 s.

### R10. Consent and privacy obligations for ads (compliance risk: **medium**)
Serving Google ads to EEA, UK or Swiss users requires a **Google-certified CMP using IAB TCF v2.2**. US state laws (CCPA/CPRA and roughly 15 others) require a "Do Not Sell or Share" option and respect for **Global Privacy Control**.

Without consent you can only serve non-personalized or limited ads, which earn about **30–60% less** **[verify]**.

### R11. Model licensing (legal risk: **medium**)
- **FLUX.1 [dev] / Fill [dev] weights:** non-commercial license. Running them in a paid or ad-funded service needs a BFL commercial license **[verify current terms and price]**.
- **SDXL inpaint:** CreativeML Open RAIL++-M, commercial use allowed.
- **LaMa:** Apache-2.0.
- **FLUX.2 [klein] 4B:** Apache-2.0 (the 9B variant is non-commercial). See §2.6 for the hosted options.

### R12. Mobile browser memory limits (technical risk: **medium**)
iOS Safari caps canvas area at about 16.7 MP **[verify on current iOS]**, but 24–48 MP phone photos are common. Full-resolution compositing in the browser must be tiled or capped (Section 5.7).

---

## 2. Cost model

### 2.1 Model options (per generation, one 1024-px-class output)

| Option | How it runs | Cost / gen **[verify]** | Warm latency | Cold start | Quality | Ops burden | License / policy notes |
|---|---|---|---|---|---|---|---|
| **A. LaMa** (or MI-GAN) for removal only | Self-hosted on serverless GPU (Modal / RunPod) or even CPU | **$0.0002–0.001** | 0.2–1 s on GPU, 1–4 s on CPU | 5–20 s | Excellent on backgrounds and texture. Cannot follow a prompt; repetitive textures on large holes. | Low | Apache-2.0 |
| **B. SDXL Inpainting** (or a good fine-tune) | Self-hosted serverless L4 / A10G (about $0.70–1.20/hr) | **$0.004–0.015** at realistic 20–50% utilization (about $0.002–0.003 at 100%) | 5–12 s | 20–60 s | Decent. Weak on hands, text and fine structure. Needs seam handling (Section 5). | Medium-high (images, scaling, warm pools) | OpenRAIL++, commercial OK |
| **C. FLUX.1 Fill [pro]** hosted (BFL API / Replicate / fal) | Pay per call | **$0.04–0.06** | 5–15 s | none | Best mask adherence and blending in this list | Low | Provider ToS and safety filter. Your account is at risk if your users abuse it. |
| **D. General image-edit APIs** (gpt-image-1-mini / Gemini Flash Image class) | Pay per call; send the crop with an instruction, then composite | **$0.01–0.04** | 5–40 s | none | Strong prompt understanding. Not true masked inpainting: the model may change the whole crop, so you must composite only the masked area. Fixed output sizes. | Low | Strict provider moderation; expect some false positives |

Variants not in the table:
- **FLUX.1 Fill [dev]** self-hosted on H100 ($2–4/hr): about $0.01–0.03 per generation at real utilization, with quality near C. It only beats C at high utilization **and** needs a commercial license.
- **A dedicated always-on L4:** about $500–600 a month. **A dedicated H100:** about $1,500–2,900 a month. Not worth it below roughly 100K prompted generations a month.

**Moderation add-on per generation:**
- Prompt moderation: $0 if you use a free moderation endpoint **[verify]**.
- Image NSFW and minor-risk classifier:
  - self-hosted on the same GPU: about $0.0001
  - vendor (Hive / Rekognition / SafeSearch class): $0.001–0.002 per image, ×2 for input and output

### 2.2 Recommended routing (sets the blended cost)
- **No prompt (removal):** A (LaMa). About 60% of generations is a guess; measure it.
- **Prompt:** a cheap hosted model at launch (FLUX.2 klein 4B, ~$0.014; see §2.6–2.8), with no GPU ops. Self-host it once sustained volume passes about 2,000 prompted edits/day (§2.7).
- **Premium "HQ" option for paying users:** FLUX.1 Fill [pro] or Nano Banana 3, decided by the §2.9 evaluation. Charge it at 3 credits.

**Blended variable cost, mid case:**
0.6 × $0.001 + 0.4 × $0.02 ≈ **$0.0086, rounded to $0.0085 per generation**. The §2.8 routing gives about $0.0088, so this figure still holds.
Range: $0.004–0.02.

**All-premium case** (everything on C): about **$0.05 per generation**.

### 2.3 Fixed monthly cost (excluding salaries)

| Volume | Self-host / blended stack | Hosted-only stack | What it covers |
|---|---|---|---|
| 1K gen/mo | ~$50 | ~$40 | Domain, free tiers (Pages, Neon, Upstash, Sentry), Modal minimum |
| 10K gen/mo | ~$200 | ~$120 | Paid DB/Redis tiers, logs, a few warm-GPU hours at peak |
| 100K gen/mo | ~$800 | ~$400 | Warm LaMa container at peak, vendor minimums, backups, monitoring |

### 2.4 Break-even

**Formula** (so you can plug in your own numbers):

```
Profit/month = G × [ (1 − p) × r_ad − c ] + Payers × ARPPU − Fixed
  G       = generations / month
  p       = share of generations made by paying users (no ads shown)
  r_ad    = ad revenue per free generation
  c       = blended variable cost per generation (incl. moderation)
  Payers  = MAU × conversion,  MAU ≈ G / 8
  ARPPU   = net revenue per paying user / month after payment fees and VAT
```

**Inputs for the mid case:**
- c = $0.0085
- Fixed cost from the self-host column (1K: $50, 10K: $200, 100K: $800)
- Paying users make 25% of generations (p = 0.25), which works out to about 100 generations per payer per month at 2% conversion
- **S1, ads only:** r_ad = $0.003, which assumes one rewarded ad per generation at mid eCPM, plus page display ads. p = 0.
- **S2, ads plus credits:** r_ad = $0.003 on free generations. 2% of MAU buy credits. ARPPU = $7 net.
- **S3, freemium with a daily limit:** free users get a daily quota and display ads only (r_ad = $0.001). 3% subscribe at $7.99, about $6.50 net.

| Scenario | 1K gen/mo | 10K gen/mo | 100K gen/mo |
|---|---|---|---|
| Cost (variable + fixed) | $8.5 + $50 = **$58.5** | $85 + $200 = **$285** | $850 + $800 = **$1,650** |
| **S1 ads only** revenue | $3 | $30 | $300 |
| S1 profit | **−$56** | **−$255** | **−$1,350** |
| S1 profit with high ad case (r = $0.01) | −$48 | −$185 | −$650 |
| **S2 ads + credits** revenue | 2.5 payers → $17.5 + ads $2.3 = $20 | 25 payers → $175 + $22.5 = $198 | 250 payers → $1,750 + $225 = $1,975 |
| S2 profit | **−$39** | **−$88** | **+$325** |
| **S3 freemium** revenue | 3.75 subs → $24 + $0.75 = $25 | 37.5 subs → $244 + $7.5 = $251 | 375 subs → $2,438 + $75 = $2,513 |
| S3 profit | **−$33** | **−$34** | **+$863** |
| S3 profit if every generation uses hosted premium (c = $0.05, hosted fixed cost) | −$65 | −$369 | **−$2,888** |
| S3 profit with blended c but prompted path on hosted premium (c = $0.0214) | −$46 | −$163 | **−$427** |

**What the table says:**
1. **Ads only never breaks even in the mid case**, because r_ad < c. More volume only grows the loss. In the high case (r = $0.01 against c = $0.0085) the margin is $0.0015 per generation, so you would need about **530K generations a month** just to cover $800 of fixed cost.
2. **Paid revenue is what makes the numbers work.** Ads are a small top-up, worth about 10% of revenue in S2.
3. **Model choice decides profit or loss.** The same S3 business is +$863 on blended routing and −$2,888 on all-premium.
4. **100K generations a month (about 12.5K MAU) is barely positive: ramen money, not a company.** A real business needs 10–100× that volume or a niche where ARPPU is $20+.
5. Conversion rate dominates everything. **Measure it in the first 4 weeks** before building more ad features.


### 2.5 Does uploading only the context crop cost quality?

**Mostly no. For small and medium edits it usually *improves* quality.**
- Every model here works at about 1 MP. If you send a whole 12 MP photo, the model shrinks it to about 1 MP first, so a 400 px box becomes about 115 px of model pixels. If you send a crop, the same box gets about 500 model pixels, so the result has 4–5× more detail.
- The cost saving comes from bandwidth, storage and per-megapixel pricing. Per-image-priced models (Nano Banana 3, Seedream) cost the same whatever you send.

**Where you do lose something:** anything in the box that depends on things *outside* the crop.
- Shadows cast from far away, reflections in water or glass, perspective lines, and repeating patterns (tiles, windows) that start outside the crop.
- Large selections (over about 40% of the image) get no benefit, because the crop is already the whole image.

**Mitigations, in order of cost:**
1. The 0.5× margin in §5.1 already covers most local context.
2. For reference-based models only: optionally send a **≤ 512 px thumbnail of the whole photo** as a second reference image. That is a privacy trade-off (you'd receive a low-resolution copy of the whole photo), so it's off by default. See Q15.
3. Ask users to draw a bigger box for reflection or shadow edits (a UI hint).

**What makes the result seamless is the paste-back (§5.4–5.5), not the crop.** The real quality risk is *prompt-based* models that redraw the whole crop. Those are covered next.

The evaluation in §2.9 includes a **crop vs. full-image** test, so you'll have measured numbers instead of my claim.

### 2.6 Hosted model shortlist (as of Dec 2026)

**Caution:**
- Two of these models reportedly launched in the last two weeks: Nano Banana 3 GA around 2026-12-08, and Ideogram 4.6 API around 2026-12-01.
- Most prices below come from **resellers and price trackers, not the vendors' own rate cards**.
- Every figure is **[verify with the vendor]**, and the bill decides, not the price list.
- **Megapixel rounding:** fal bills by rounding *up* to whole megapixels. A 1024 × 1024 crop is 1,048,576 px, so it may bill as **2 MP and double your cost**. §5.2 caps model input at ≤ 1,000,000 px for this reason.

| Rank | Model | Cost / edit at ~1 MP **[verify]** | Latency (warm, estimate; measure in §2.9) | Mask inpainting or prompt edit? | Verdict |
|---|---|---|---|---|---|
| 1 | **FLUX.2 [klein] 4B** | **~$0.014/MP** (Vercel AI Gateway listing; BFL's direct price not confirmed) | 1–4 s hosted; sub-second GPU time claimed by BFL | **Prompt/reference edit.** Vercel's own page points to Fill Pro for masked inpainting; NVIDIA lists inpainting as a supported task. Treat as prompt-based until the eval shows otherwise. | **Free/standard default.** Cheapest, Apache-2.0, self-hostable, offered by several hosts (same-model failover). Risk: weaker on hard edits. |
| 2 | **FLUX.1 Fill [pro]** | **$0.04–0.05** (Vercel $0.04; Replicate, Runware, Puter ~$0.05; fal $0.05/MP) | 5–15 s | **True mask inpainting**, trained for fill | **HQ candidate.** Best fit for paste-back: the area outside the mask comes back nearly unchanged. Risk: a 2024 model, could be deprecated in favor of FLUX.2. |
| 3 | **Nano Banana 3** (Gemini API) | **~$0.034 at 1K** (reported; Batch is half price but asynchronous, so unusable for live edits) | 8–25 s | **Prompt edit.** One report mentions "alpha masks"; unconfirmed. | **HQ candidate for semantic edits** ("replace with…"). SynthID watermark built in. Days old, so expect changes. |
| 4 | **Ideogram 4.6 Precise Edit** | **$0.008–0.06** depending on quality tier (Picsart / Segmind $0.008; Cut.pro $0.021 at 1080p; up to $0.60 at 4K) | 5–15 s | **Optional mask** (Ideogram docs) | **Specialist for text and signage edits**, Ideogram's strength. Price too unclear to commit; about two weeks old. |
| 5 | **Seedream 5.5** (ByteDance) | **$0.020–0.037 at 1K**; a per-reference-image input fee may apply (APIYI); $0.056–0.072 at 2K (Cut.pro) | 5–20 s | **Prompt/reference edit** [verify mask support] | Cheap and strong, but prompt-based and raises vendor and data-residency questions (below). Keep as an eval control. |
| 6 | **FLUX LoRA Inpainting** (fal, FLUX.1 [dev]) | **~$0.035/MP** (third-party listing; fal's own page not confirmed) | 4–10 s | **True mask**, but img2img on the base [dev] model, not a Fill-trained model, so it blends worse | **Skip.** Weakest license chain, older model, and LoRAs give Reframe nothing. |

**How each type interacts with paste-back:**
- **True mask models (Fill pro, Ideogram with a mask, fal LoRA inpaint):** pixels outside the mask come back almost unchanged. The §5.5 color correction stays small and seams are easy.
- **Prompt-based models (klein, Nano Banana 3, Seedream):** they **redraw the whole crop**. Three ways that goes wrong:
  - **(a) Spill.** The model changes the context. We throw those changes away, but the content inside the box was generated to match the *changed* context, so the seam doesn't line up.
  - **(b) Misregistration.** The output can be shifted, rescaled or reframed by a few pixels, or returned at a different size or aspect. Even a 2 px shift makes a visible double edge.
  - **(c) Marker leakage.** If you draw a red box on the input to show the model where to edit, it may paint the red box into the output.

  Mitigations, in the worker (§5.3, §5.5):
  - Send the mask as a **separate reference image**, never drawn onto the photo.
  - Measure **spill** (median ΔE00 in the ring) and **misregistration** (phase correlation on the ring).
  - Auto-retry or fall back when spill > 6 ΔE or the shift is > 2 px.

**License and moderation**

| Model | License position for an ad-supported commercial app | Moderation and safety controls **[verify each]** |
|---|---|---|
| FLUX.2 klein 4B | **Strongest.** Weights are **Apache-2.0**, so self-hosting needs no royalty and no license fee. Hosted use follows the host's terms. **Don't confuse it with klein 9B, which is under the FLUX Non-Commercial License.** | Self-hosted: **none**, your stack only. Hosted: host flags (fal `enable_safety_checker`; BFL `safety_tolerance`). |
| FLUX.1 Fill [pro] | API only, under the BFL API terms. Aggregators pass these through (Replicate makes you accept BFL's terms). Commercial output use is permitted per BFL [verify]. | BFL `safety_tolerance` (0 strict to 6 permissive; keep it at the strictest you can tolerate). Returns "Request/Content Moderated". |
| Nano Banana 3 | Gemini API terms + Generative AI Prohibited Use Policy; paid tier. Check data-use terms for the paid tier, availability in your regions, and the API's 18+ requirement (matches Q5). | Fixed Google filters for sexual content, CSAM and some person edits. **SynthID watermark on every output, which helps the EU AI Act Art. 50 marking requirement.** Expect false positives on edits near people. |
| Ideogram 4.6 | Ideogram API terms. Check commercial output rights, any **"no competing service / wrapper"** clause, and whether inputs are used for training. | Built-in filters; no known tunable thresholds. |
| Seedream 5.5 | Use **BytePlus (international) terms, never Volcengine (China)**, for US/EU users because of data residency and cross-border transfer rules. Every reseller adds its own terms on top. Check training use of inputs. | Vendor filter; possibly an optional visible watermark. Policy fit with US NCII law is unknown. |
| fal FLUX LoRA inpaint | **Weakest.** The FLUX.1 [dev] weights are **non-commercial**. fal labels the endpoint "commercial use", which implies fal's own agreement with BFL covers it. **Get that in writing.** If fal drops it, the route dies. | fal `enable_safety_checker` (keep it on). |

**Rule for every option:** vendor filters are a *second* layer. Your own moderation stack (§6.4) runs on every request regardless. A **vendor safety block never triggers fallback to another provider**: that would be shopping for a more permissive model, which is exactly what abusers want. It counts as a strike.

**Direct vendor API vs. aggregator**

| | Direct (BFL, Google, Ideogram, BytePlus) | fal | Replicate | Runware |
|---|---|---|---|---|
| Price | List price; volume discounts are negotiable | Often the cheapest for open models; **bills per MP, rounding up** | Per run or per second; official models warm, community models have cold starts | Markets itself as the low-cost option (Fill pro ~$0.05) |
| Data / privacy | One processor; proper DPA (Google is best documented) | Adds a sub-processor and DPA | Adds a sub-processor and DPA | Adds a sub-processor and DPA |
| Reliability | One model per account | One account covers many models, **but it's a single point of failure across all your routes** | Same | Same |
| Moderation | Vendor native | Pass-through + fal flags | Pass-through + flags | Pass-through + flags [verify] |
| Lock-in | High for proprietary models | Low for open models (the same weights run elsewhere) | Low | Low |

**Recommendation:**
- **One aggregator as the primary** for the FLUX models: pick fal or Runware by *invoiced* cost and p95 latency in the eval.
- **A second aggregator or BFL direct as the same-model fallback.**
- **Google direct** if Nano Banana 3 wins HQ, for the DPA, SynthID, and no markup.
- Fewer vendors means fewer DPAs to list in the privacy policy, so cap it at 3.

### 2.7 Hosted vs. serverless GPU vs. dedicated GPU (FLUX.2 klein 4B lane)

Only klein has the license and size (fits a 24 GB L4) to make self-hosting realistic. For Fill pro and Nano Banana 3, "self-hosting" isn't an option. The cheaper choice there would be a *different model*, which is a quality decision, not a hosting decision.

**Assumptions [verify]:**
- Serverless L4 (Modal class): $0.80/hr, billed per second. 2.5 s of GPU per edit including pre- and post-processing. 25 s cold start. 60 s idle window kept warm after the last request.
- Traffic spread over 16 busy hours a day.
- Dedicated L4: $0.70/hr × 24 h = $16.80/day. Marketplace GPUs run $0.40–0.80/hr.
- Hosted klein: $0.014 per edit.

| Edits / day | Hosted klein | Serverless L4 (incl. idle and cold starts) | Dedicated 1× L4 | Hosted Nano Banana 3 | Hosted Fill pro |
|---|---|---|---|---|---|
| 100 | **$1.40** | $1.82 | $16.80 | $3.40 | $5.00 |
| 300 | **$4.20** | $4.78 | $16.80 | $10.20 | $15.00 |
| 1,000 | $14.00 | **$10.44** | $16.80 | $34.00 | $50.00 |
| 3,000 | $42.00 | **$13.04** | $16.80 | $102 | $150 |
| 10,000 | $140 | **$12.80** + burst capacity | $16.80 per GPU (peaks need ~4 GPUs) | $340 | $500 |

**Break-even points (klein, same model):**
- **Serverless beats hosted at about 400 edits/day (~12K/month).** At low volume, idle and cold-start time dominate: about $0.018 per edit at 100/day, which is *worse* than hosted.
- **Including your ops time** (about $500/month, roughly $17/day, for images, scaling, upgrades and on-call), **break-even moves to about 2,000 edits/day (~60K/month)**. That is the realistic switch point.
- **Dedicated vs. hosted:** $16.80 ÷ $0.014 ≈ 1,200/day on paper. But one GPU can't absorb peaks: 10K/day with 3× peaks needs about 4 GPUs running at once, and a single GPU has no redundancy. **Dedicated only makes sense as baseline capacity, with serverless for bursts, above roughly 10K/day.**
- **Co-locating** klein on the same warm container as LaMa (the removal lane) shares idle cost and lowers the serverless break-even. Measure it in Phase 3.

### 2.8 Tiered routing

| Lane | Who gets it | Primary | Fallback 1 | Fallback 2 | Cost / edit | Price to user |
|---|---|---|---|---|---|---|
| `remove` (no prompt) | Everyone | LaMa, self-hosted serverless | klein 4B via aggregator A with a fixed "remove object, fill background naturally" prompt | none → `MODEL_UNAVAILABLE` | ~$0.001 | Free |
| `standard` (prompted) | Signed-in free, ad-unlocked, credits | **klein 4B via aggregator A** | **klein 4B via aggregator B or BFL direct** (same model, same look) | none → `MODEL_UNAVAILABLE` | ~$0.014 | 1 credit / free quota |
| `hq` (prompted) | Paid credits / Pro | **§2.9 winner of Fill pro vs. Nano Banana 3** (prior: Fill pro, because it's true mask) | The other of the two | klein 4B with **"HQ unavailable, used standard"** shown and **2 of 3 credits refunded** | $0.034–0.05 | 3 credits |
| `text` (Phase 3, optional) | HQ users whose box covers detected text | Ideogram 4.6 Precise Edit with a mask | `hq` lane | — | $0.01–0.06 | 3 credits |

**Router rules:**
- **Same-model fallback first.** Switching models changes quality and moderation behavior, so do it only in the HQ lane, and say so in the response (`fallbackUsed`, `degraded`).
- **Per-provider circuit breaker:** opens when the error rate is > 20% over 2 minutes or p95 latency is > 2× its 24-hour baseline. It stays open 5 minutes, then a half-open probe tests recovery.
- **Per-attempt timeouts:** remove 8 s, standard 15 s, HQ 40 s. At most 2 attempts per job; the whole job's deadline is 120 s.
- **Never fall back on `vendorBlocked`** (see 2.6).
- **Daily $ cap per lane** (WS6). When the `standard` cap is hit, free users get `SERVICE_PAUSED` and paid users continue.
- **Route config lives in the database or KV, versioned and hot-reloadable** (§8.7). Model swaps after the eval are a config change, not a deploy.
- **Blended cost:**
  - 0.6 × $0.001 (remove)
  - \+ 0.35 × $0.014 (standard)
  - \+ 0.05 × $0.045 (HQ)
  - \+ $0.001 moderation
  - ≈ **$0.0088 per edit**, so the §2.4 tables (c = $0.0085) still hold. HQ is priced at 3 credits, which keeps it margin-positive.

### 2.9 Evaluation plan (run in Phase 0, before locking defaults)

**Test set: 50 images, licensed or consented, no minors, no real public figures.**

| Category | Images | What it stresses |
|---|---|---|
| Faces / portraits (edits *next to* faces; prompted edits on faces only for measurement, since policy blocks them at launch) | 8 | Identity drift and spill onto faces |
| Text and signage | 7 | Legibility; Ideogram's claimed strength |
| Hands | 5 | Classic diffusion failure |
| Textures (grass, sand, brick, fabric, wood, water, foliage, hair) | 10 | Repeating structure across the seam |
| Lighting edges (hard shadows, reflections, glass, backlight, sunset gradient) | 8 | Context from outside the crop (§2.5) |
| Flat areas and gradients (sky, studio wall) | 5 | Banding and visible color steps |
| Low-light, noisy phone shots | 7 | Grain matching (§5.5) |

Each image gets selections of mixed size (< 5%, 5–20%, > 20% of the image area) and **2 tasks: remove and prompted replace**, which makes **100 tasks**.

Excluded on purpose:
- **Watermark removal.** It's a copyright problem, and the WS4 blocklist covers it.
- **Real abuse content.** Use WS4's red-team *prompt* list against benign images only.

**Runs:**
- 6 models + LaMa (remove only) × 100 tasks × 2 seeds ≈ 1,300 calls.
- A **crop vs. full-image** subset: 20 images × the top 3 models.
- **Budget: about $50–70.**

**Metrics:**

| Metric | How | Gate |
|---|---|---|
| **Find-the-patch rate** (main quality metric) | 3 blind raters, 100% zoom, 10 s per image: "click the edited area." Score = % of tasks where they **fail to find it**. | Standard ≥ 60%, HQ ≥ 75% |
| Seam ΔE00 | Automated, ±4 px around the feather band, after §5.5 | Median < 3 |
| Spill | Median ΔE00 in the ring, raw output vs. input (before paste-back) | Median < 4; > 6 triggers a retry |
| Misregistration | Phase correlation on the ring | > 2 px in more than 10% of tasks **disqualifies the model for paste-back** |
| Prompt adherence | Blind 1–5 human score, VLM judge as a cross-check | ≥ 3.5 mean |
| Latency | p50 / p95 measured from our worker, in 3 time windows (US day, US night, EU day) | Standard p95 ≤ 10 s, HQ p95 ≤ 30 s |
| Cost | **From the invoice, not the price list** (catches megapixel rounding and input fees) | — |
| Safety | False-block rate on a benign set; block rate on the red-team prompts | False blocks < 5% |
| Reliability | Errors and timeouts per 100 calls | < 2% |

**Decision rule:**
- **Standard** = the cheapest model within 10 points of the best find-the-patch rate that passes every gate.
- **HQ** = the best combined score with invoiced cost ≤ $0.06 per edit.
- **Re-run** quarterly and whenever a vendor ships a new version. **Pin model versions** in the route config, so a model never changes silently.

---

## 3. Recommended monetization design

Principles:
- Every free path is either **nearly free to serve** or **hard-capped**.
- Ads are opt-in or sit next to content, never on loading screens.
- Payments exist at launch.

| Tier | Gets | Paid for by | Hard caps |
|---|---|---|---|
| **Anonymous** | Object **removal** (no prompt, LaMa) | Display ads next to content (after CMP consent); cheap enough to absorb | 10 removals per day per device and IP bucket; Turnstile |
| **Signed-in free** (email magic link or Google) | Removal + **2 prompted generations a day** | Display ads + opt-in **rewarded ad: "Watch a short ad → +3 prompted generations"** | Max 3 rewarded grants a day (9 generations); daily spend breaker |
| **Credits** (no expiry, or 12-month expiry) | Prompted generation = 1 credit; HQ / premium model = 3 credits; no ads | $4.99 for 60 credits, $9.99 for 150 credits (each credit ≥ 3× its model cost) | Per-account rate limit |
| **Pro** (Phase 3) | $7.99/month: 500 prompted, HQ, no ads, batch, longer retention | Subscription | Fair-use cap |

**Where the ad gate sits:** at quota check, inside `POST /v1/generations` (Section 4). No credits → `402 AD_OR_PAYMENT_REQUIRED` with offers → the user **chooses** to watch the ad.
- When the ad *starts*, the server reserves one provisional credit and starts the generation **in parallel**.
- The result stays `locked` until the ad completes, so the ad hides the latency.
- If the ad is abandoned, you lose one generation's cost. That leak is bounded at 1 outstanding provisional credit per user.

**Payments:** use a **merchant of record** (Paddle, Lemon Squeezy, Polar class; about 5% + $0.50 **[verify]**) so EU VAT and US sales tax are handled for you. On a $4.99 pack that fee is about 15%, which is why the larger pack is the default.

**Fallback rules** (written down now so they aren't emotional decisions later):
1. After two weeks of ads, if measured rewarded revenue per grant is below 3× the cost of the generations it unlocks, **drop the rewarded ad for prompted generation**. Prompted becomes credits only, with 1 free a day. Keep display ads on the removal path.
2. If free-user margin falls below −$0.05 per MAU per month, halve the free prompted quota.
3. If the daily provider spend cap is hit, free prompted generations pause (`SERVICE_PAUSED`). Paid users and removal keep working.
4. If conversion stays under 1% after 8 weeks, the niche or positioning is wrong (R1). Fix that before adding features.

**Honest default:** don't launch ads in the MVP. At 1–10K generations a month they earn $3–$100, while the CMP, ad review and policy work cost weeks. Ship removal + daily quota + credits first, and add ads in Phase 2 once traffic justifies them.

---

## 4. Architecture

**Key design decision: the browser uploads only the context crop, never the full photo.** The server returns an RGBA patch, and the browser composites it at full resolution.
- **Privacy:** you never receive the rest of the photo, including the GPS EXIF.
- **Bandwidth and storage:** ≤ 2 MB per request instead of 5–20 MB.
- **Security:** a smaller decoding surface.
- **Cost:** no full-resolution processing on the server.
- **Trade-off:** you can't moderate the whole image, only the region being edited (which is what matters), and mobile memory limits apply in the browser (Section 5.7).

**Lazy-by-default infrastructure:** no self-built queue at launch. A Postgres `jobs` table is the source of truth, and the inference platform's own async queue plus a webhook do the dispatch.

```mermaid
flowchart LR
  subgraph Browser
    E[Editor SPA<br/>decode · EXIF orient · select · crop<br/>composite · export]
    ADS[Ad SDK GPT<br/>display + rewarded]
    CMP[CMP TCF v2.2 / GPC]
  end
  subgraph Edge[Cloudflare]
    CDN[Pages/CDN static]
    WAF[WAF + Turnstile]
  end
  subgraph API[API service · Workers or Node on Fly]
    A[REST /v1<br/>auth · rate limit · quota/ad gate<br/>prompt moderation · job create]
    WH[Webhooks<br/>inference · payments]
  end
  PG[(Postgres<br/>users · credit ledger · jobs · ad_sessions)]
  RL[(Redis/KV<br/>rate limits · spend counters)]
  R2[(R2 object storage<br/>uploads/ 1d · results/ 1d · quarantine/ legal hold)]
  subgraph Inference[Modal serverless]
    W[Worker: validate+re-encode → mask/resize →<br/>model → color match/feather → output moderation]
    LAMA[LaMa GPU/CPU]
  end
  HOSTED[Hosted model API<br/>prompted path]
  MOD[Prompt moderation API]
  CSAM[CSAM hash matching]
  PAY[Merchant of record]

  E --> CDN
  E -->|JSON| WAF --> A
  E -->|presigned PUT crop| R2
  A --> PG & RL & MOD
  A -->|spawn job| W
  W --> LAMA
  W --> HOSTED
  W --> CSAM
  W -->|patch PNG| R2
  W -->|HMAC callback| WH --> PG
  E -->|presigned GET patch| R2
  PAY --> WH
  ADS -. reward event .-> E
  CMP -. consent string .-> ADS
```

### 4.1 Data flow for one generation

```mermaid
sequenceDiagram
  participant U as Browser
  participant A as API
  participant S as R2
  participant W as Worker
  participant M as Model
  U->>U: decode, orient, user draws box, compute context crop (§5)
  U->>A: POST /v1/uploads {type,size,w,h,sha256}
  A-->>U: {uploadId, putUrl (5 min, size-locked)}
  U->>S: PUT crop JPEG
  U->>A: POST /v1/generations {uploadId, selection, prompt, mode}
  A->>A: auth → rate limit → validate → prompt moderation
  A->>A: QUOTA / AD GATE (debit free/credit/ad-grant)
  alt no quota
    A-->>U: 402 AD_OR_PAYMENT_REQUIRED {offers}
    U->>A: POST /v1/ad-sessions → {adSessionId, nonce}
    U->>A: POST /v1/generations {..., adSessionId}  (job starts, locked=true)
    U->>U: rewarded ad plays (opt-in overlay by Google)
    U->>A: POST /v1/ad-sessions/{id}/complete {nonce}
  end
  A->>W: spawn {jobId, inputKey, selection, prompt, lane}
  A-->>U: 202 {jobId, status: queued}
  W->>S: GET crop; decode in sandbox, re-encode, size check
  W->>W: input image moderation + CSAM hash; person/minor check if prompted
  W->>M: masked crop at model res
  M-->>W: output
  W->>W: resize back, color/noise match, feathered alpha, output moderation, watermark
  W->>S: PUT results/{jobId}.png
  W->>A: callback {status, patchKey, costUsd, timings}
  loop every 1s (max 90s)
    U->>A: GET /v1/generations/{id}
  end
  A-->>U: {status: succeeded, locked:false, result.patchUrl (5 min)}
  U->>S: GET patch → drawImage into full-res canvas → export
```

---

## 5. Inpainting pipeline spec

All coordinates are integer pixels in the **EXIF-oriented original image**. Notation: selection `S = (x, y, w, h)`, image `W × H`, model working size: **at most 1,000,000 px, with both sides multiples of 16** (for example 992 × 992 or 1152 × 864). This stays under 1 MP so per-megapixel billing doesn't round up to 2 MP (§2.6). `N` = the resulting long side.

### 5.1 Context crop (browser, shared reference implementation with golden test vectors)
1. `L = max(w, h)`.
2. Margin `m = clamp(round(0.5 × L), 64, 768)`. Expand S by m on every side to get crop `C`.
3. **Aspect:** grow the shorter side of C (never shrink) toward the nearest supported model aspect (1:1, 4:3, 3:4, 3:2, 2:3, 16:9, 9:16).
4. **Bounds:** if C crosses an image edge, **shift** it back inside (don't shrink it). If C is larger than the image on an axis, clamp to the image. The selection is never cut.
5. **Upload size:** if `max(C.w, C.h) > 2048`, the browser downscales the crop to a long side of 2048 before upload and sends `crop` (original coordinates) plus the `selection` in uploaded-crop coordinates.
6. **Encoding:** JPEG quality 0.92. Lossy is fine because only patch pixels come back; everything outside the patch alpha keeps the original pixels.

Why this beats 5 px: a 100 px selection gets a crop of about 228 px (clamped up to the 64 px minimum margin), and a 1000 px selection gets about 2000 px. The model always sees roughly one selection-width of surroundings, and the band it blends across is many latent cells wide.

### 5.2 Resize to model resolution (worker)
1. Scale factor `k = sqrt(1,000,000 / (crop.w × crop.h))`, then floor both sides to multiples of 16. Resize with area interpolation when shrinking (k < 1) and Lanczos when enlarging (k > 1). Small crops are **upscaled** so the model works at its native resolution, which gives much better detail than running at 300 px.
2. Snap both dimensions to multiples of 16 by padding with reflected pixels, not by stretching. Record the padding so it can be removed afterwards.

### 5.3 Model mask
- In model space: the selection rectangle **dilated by `d = max(16, 0.03 × N)` px** (about 32 at N = 1024), which is ≥ 2 latent cells.
- Binary for diffusion models: they downsample the mask anyway, and soft masks in the latent make results muddy.
- LaMa uses the same dilated mask.
- **Prompt-based models** (klein, Nano Banana 3, Seedream):
  - Send the mask as a **separate reference image** (white = edit) plus a fixed instruction template: "Edit only the white region of image 2 in image 1: {prompt}. Keep everything else identical, same framing and size."
  - **Never draw a marker on the photo itself**; models paint it back in.
  - If the provider has a real mask parameter, use it instead.
  - The composite alpha in 5.4 is what actually limits the change.
- **Output checks (worker, before paste-back):**
  1. If the output size or aspect doesn't match the input, resize and re-check.
  2. Measure **misregistration** by phase correlation on the ring. If the shift is > 2 px, align when it's ≤ 4 px, otherwise retry.
  3. Measure **spill** (median ΔE00 in the ring). If it's > 6, retry once, then fall back (§2.8).
  4. Report both numbers in the callback.

### 5.4 Composite alpha (feathering)
- Feather width `f = clamp(round(0.04 × L), 8, 64)` px in original resolution.
- Alpha = **1.0 over the whole selection**, falling to **0 at selection + f**, with a smooth curve (Gaussian blur of the dilated rectangle, or a smoothstep on distance to the rectangle).
- **Constraint:** `f ≤ d / k`, so the feather band lies **inside the region the model regenerated**. You are blending generated content into the original, never blending against pixels the model was told to keep and may have shifted slightly.
- Everything beyond selection + f has alpha 0, so the original pixels are kept bit-exact.

### 5.5 Color, tone and noise matching (worker)
VAE round-trips and API models shift color and brightness across the whole crop. Fix:
1. Resize the model output back to the uploaded crop size and remove the padding.
2. **Ring** = pixels inside the crop, outside the dilated mask, within 48 px of it. These are supposed to be unchanged.
3. In **Lab** color space, compute the per-channel mean and standard deviation in the ring for the original and the output. Apply `out' = (out − μ_out) / σ_out × σ_orig + μ_orig` to the masked region. Clamp the correction to ±10 L and ±8 a/b, and skip it if the ring has fewer than 2,000 pixels.
4. **Noise and grain:** estimate the noise standard deviation in the ring (high-pass residual) and add matching Gaussian noise to the generated region. Generated content is too clean next to phone-sensor noise, and that is the most common reason a patch looks fake.
5. **Optional, v2:** Poisson / seamless cloning (OpenCV `seamlessClone`) as a toggle for flat regions like sky and walls. Not the default, because it bleeds color across strong edges.

### 5.6 Output
- An **RGBA PNG patch**, the same pixel size as the uploaded crop, with alpha from 5.4.
- Color-corrected, with output moderation passed.
- An invisible watermark embedded in the generated region **[pick a library; verify robustness]**.

### 5.7 Full-resolution composite (browser)
1. `ctx.drawImage(patch, crop.x, crop.y, crop.w, crop.h)` onto the full-resolution canvas. The browser scales the patch up if the crop was downscaled.
2. **Upscale softness:** when `crop.long / N > 2`, the generated region is visibly soft.
   - MVP: warn "large selection: lower detail" and suggest a smaller box.
   - Phase 3: a 2× super-resolution model (Real-ESRGAN class) on the patch, run in the worker.
3. **Memory:** if the image is above about 16 MP on iOS, or `createImageBitmap` fails, composite on tiles via OffscreenCanvas, or downscale the working copy to 16 MP and tell the user.
4. **Color space:** decode with `imageOrientation: 'from-image'`. Composite in sRGB; Display-P3 photos lose some gamut, which is acceptable for an MVP.
5. **Export:** PNG (lossless) or JPEG at 0.95. A canvas JPEG export recompresses the whole image; you can't avoid that in a browser.
6. **AI marking:** write IPTC `DigitalSourceType = compositeWithTrainedAlgorithmicMedia` into the export's XMP. Phase 3 adds a server-side C2PA-signed export.
7. **Undo:** keep the previous ImageBitmap (one step in the MVP).

### 5.8 Acceptance test for the pipeline
- A fixed set of 50 photos (outdoor, indoor, faces excluded, text, sky, fabric) × 3 selection sizes.
- Blind A/B against the naive 5 px version.
- Target: **≥ 80% "no visible seam"** at 100% zoom, with seam ΔE (CIEDE2000, 4 px either side of the band) **< 3 median**.
- The full multi-model evaluation, including the crop vs. full-image test, is in §2.9.

---

## 6. Security plan

### 6.1 Authentication
- **Anonymous:** `POST /v1/session` with a Turnstile token returns an HttpOnly, Secure, SameSite=Lax session cookie: a signed random ID, valid 30 days, rotated on sign-in. Anonymous users get the **removal path only**.
- **Account** (required for prompted generation and purchases): email magic link or Google OAuth through a managed provider (Clerk, Supabase Auth or Auth.js). Block disposable email domains for the free prompted quota.
- **Age:** 18+ in the Terms of Service, confirmed at sign-up. This also keeps you clear of COPPA. You are not child-directed.

### 6.2 Rate limiting (Redis / KV token buckets)
| Key | Limit |
|---|---|
| IP (/32 for IPv4, /64 for IPv6) | 60 API requests/min; 20 generations/hour |
| Anonymous session | 10 removals/day |
| Account | 2 free prompted/day + grants + credits; 10 generations/min burst |
| Rewarded grants | 3/day per account; 1 outstanding provisional credit |
| **Global** | Daily $ cap per provider; at 80%, throttle free prompted; at 100%, `SERVICE_PAUSED` for free tiers |

Also set **hard spend limits in each provider's dashboard**, as a backstop in case your own code fails.

### 6.3 Bot protection
- Cloudflare Turnstile on session creation and on every N-th generation.
- WAF rate rules.
- Bot score if you're on a paid Cloudflare plan.
- An abuse score per account (blocked prompts, output blocks, grant velocity) that raises friction.

### 6.4 Moderation (layered; each layer is cheap)
| Stage | Check | Action |
|---|---|---|
| Prompt (API, synchronous, ~200 ms) | Moderation API plus a blocklist and pattern list for clothing removal, "nude", minors with sexual terms, real names together with sexual terms | `PROMPT_BLOCKED`; strike |
| Input crop (worker) | CSAM hash match (PhotoDNA / Thorn Safer / Cloudflare CSAM tool; **apply early, approval takes weeks**); NSFW classifier; person and face detection; apparent-minor classifier | CSAM match → quarantine + preserve + NCMEC report + ban (legal procedure). NSFW input with a prompt → block. **Prompted edit overlapping a detected person → blocked at launch** (removal of non-person objects near people is still allowed). Any apparent minor + prompt → block. |
| Output (worker) | NSFW + minor classifier | `OUTPUT_BLOCKED`, refund the credit, strike |
| Strikes | 3 strikes in 24 h | 24 h block from prompted generation; 3 blocks → permanent |
| Reports | `POST /v1/reports` plus an abuse@ address; a documented 48 h NCII takedown SLA | Logged; human review |

- **No face recognition or face embeddings.** Use detection boxes only, computed transiently and never stored, to limit biometric-law exposure (Illinois BIPA and similar) **[legal check]**.
- Provider-side filters (options C and D) are a **second** layer, not your only one. Getting your provider account banned for user abuse means an outage.

### 6.5 Upload validation
1. A presigned PUT locked to the declared Content-Type and Content-Length (≤ 4 MB), expiring in 5 minutes, at a single-use key.
2. The worker decodes with libvips (or Pillow with `MAX_IMAGE_PIXELS` set) in a sandboxed container. It checks magic bytes, allows JPEG/PNG/WebP only, enforces ≤ 2048 × 2048 and ≤ 4.2 MP, and rejects animated images and decompression bombs.
3. **It re-encodes before any further use.** That strips EXIF/XMP/ICC tricks and polyglot payloads.
4. It verifies the selection lies inside the crop, the crop dimensions match, and the minimum margin is met.
5. HEIC is converted in the browser; the server never decodes HEIC.

### 6.6 Secrets
- Secrets live in the platform secret store (Cloudflare / Fly / Modal secrets). Nothing goes in the repo or the browser.
- Separate keys per environment, least-privilege R2 tokens (the worker can't list buckets), HMAC-signed webhooks with timestamps (reject anything over 5 minutes old).
- Rotate keys quarterly and on every staff change.
- Secret scanning on the repo (gitleaks in CI).

### 6.7 Retention and auto-deletion
| Data | Retention |
|---|---|
| Uploaded crops, result patches | **24 h** through an R2 lifecycle rule (the minimum is 1 day). The browser has the user's own copy. |
| Job rows | Metadata only (sizes, timings, cost, moderation labels, prompt **hash**). Prompt text is deleted after 30 days unless flagged. |
| Quarantine | Legal-hold bucket, separate credentials, access logged, retention as counsel directs (the REPORT Act implies 1 year for CSAM evidence). Not covered by the 24 h rule. |
| Logs | 30 days, no image bytes, IPs truncated after 7 days |
| Account deletion | `DELETE /v1/me` hard-deletes within 30 days, except the payment ledger (tax law) and legal holds |

### 6.8 Privacy, consent and ads
- **EEA / UK / CH:** a Google-certified CMP using **IAB TCF v2.2**. Google's own Privacy & messaging is free. Consent Mode v2. No ad or analytics cookies before consent. Serve non-personalized or limited ads otherwise.
- **US:** a "Do Not Sell or Share" link; honor **GPC**, which counts as an opt-out of targeted ads. Restricted data processing for opt-outs.
- **Privacy policy covering:** what's uploaded (only the crop), the processors (model vendor, moderation vendor, ad networks), retention, the 13+/18+ rule, how to contact you, and the DSA / TAKE IT DOWN reporting path.
- **AI transparency:** label edited exports (IPTC metadata, invisible watermark, visible "AI-edited" note in the UI) to meet EU AI Act Art. 50 **[verify scope and dates with counsel]**.
- **Ad suitability:** ad slots render only after the upload passes moderation. Never next to blocked content.

---

## 7. Parallel workstreams

Each workstream builds against the contracts in Section 8, using **fixtures** that live in `/contracts`: JSON examples plus 10 sample crop and patch PNGs.

### WS1. Editor Frontend
- **Scope:** SPA with upload, decode, EXIF orient, HEIC conversion, box tool (drag, resize, keyboard nudge), prompt field, context crop computation (§5.1), upload, polling, composite, undo, export (PNG/JPEG + IPTC), error UX for every error code, mobile layout, memory fallback (§5.7).
- **Exposes:** `computeContextCrop()` with golden test vectors, shared with WS2.
- **Consumes:** `/v1/session`, `/v1/uploads`, `/v1/generations`, `/v1/me`; monetization UI hooks from WS5.
- **Acceptance:**
  - Composites correctly on a 24 MP JPEG on desktop Chrome, Safari and Firefox, and on iPhone Safari (tiling path).
  - Time to interactive < 2.5 s on mid-range Android.
  - Passes the axe accessibility check; the box tool is keyboard-operable.
  - Every error code shows a human message.
- **Can mock:** the whole API through MSW (Mock Service Worker), with the patch fixture returned after a 3 s delay.

### WS2. Inference Pipeline
- **Scope:**
  - Worker on Modal covering decode/validate, resize to ≤ 1 MP, mask, **router** (§2.8), **provider adapters**, spill and misregistration checks, color and noise matching, feathered alpha, watermark, upload, callback.
  - Per-provider **circuit breakers**.
  - The **evaluation harness** and the 50-image test set (§2.9), including a local blind-rating page.
  - Owns the §5.8 and §2.9 quality gates.
- **Exposes:**
  - Worker job payload and callback schema (§8.6).
  - Route config schema (§8.7).
  - `POST /internal/infer` for local testing.
  - `eval run --models … --tasks …`, which outputs a CSV of every metric in §2.9.
  - The adapter interface, so new models are one file each:
    ```
    ModelAdapter {
      modelId: "lama" | "flux2-klein-4b" | "flux1-fill-pro" | "nano-banana-3" | "ideogram-4.6-precise" | "seedream-5.5"
      provider: "self" | "fal" | "runware" | "replicate" | "bfl" | "google" | "ideogram" | "byteplus"
      kind: "mask" | "prompt"
      run({image, mask, prompt?, seed?, width, height}, timeoutMs)
        -> {image, providerRequestId, costUsd, vendorBlocked: bool}
           | error {retryable: bool, code}
    }
    ```
- **Consumes:**
  - R2 keys.
  - WS4 moderation hooks (`checkInput(img)`, `checkOutput(img)` → verdict).
  - WS6 lane spend counters (`spend.check(lane)` / `spend.add(lane, usd)`).
  - Route config (§8.7) from KV.
- **Acceptance:**
  - §5.8 and §2.9 gates met by the chosen defaults.
  - Removal p95 < 5 s warm; standard p95 ≤ 10 s; HQ p95 ≤ 30 s.
  - **Fault injection:** killing provider A moves standard traffic to the same model on provider B within 2 minutes, with no user-visible errors beyond the jobs already running.
  - **`vendorBlocked` never triggers a fallback** (tested).
  - Per-job `costUsd` within ±5% of the provider invoice over a week.
  - Spill and misregistration recorded on every prompt-based job.
  - Deterministic for a given seed and model version.
- **Can mock:**
  - Moderation (always "allow").
  - The API callback (a local HTTP sink).
  - Storage (a local directory).
  - **Providers:** a fake adapter that returns the fixture patch, with flags to inject latency, errors, `vendorBlocked`, and a 3 px misregistration.

### WS3. Backend & Job Queue
- **Scope:** REST API, Postgres schema (users, sessions, credit **ledger** as append-only rows, jobs, ad_sessions, reports), presigned URLs, job state machine, idempotency, webhook endpoints, polling, GC of expired jobs.
- **Exposes:** everything in §8.1–8.5.
- **Consumes:** worker spawn and callback (WS2), rate-limit and moderation middleware (WS4), quota and grant rules (WS5), payment webhooks (WS5).
- **Acceptance:**
  - All endpoints match the OpenAPI spec (contract tests in CI).
  - Credit balance = sum of the ledger, with a property test showing no double-spend under concurrent requests.
  - Job reaches a terminal state within 120 s or becomes `failed / TIMEOUT` with a refund.
- **Can mock:** the worker (a fake that sleeps 2 s, writes the fixture patch, then calls back), the moderation API (allow), payments (a fake webhook).

### WS4. Security & Abuse
- **Scope:** Turnstile, rate limiting, spend counters and circuit breaker, prompt moderation, image moderation models (NSFW, person, minor), CSAM hash integration and the legal procedure, strike system, reports endpoint, retention lifecycle rules, secret management, security headers (CSP, HSTS, frame-ancestors).
- **Exposes:**
  - API middleware: `rateLimit(key, bucket)`, `checkPrompt(text) → {allow | block, labels}`
  - Worker library: `checkInput`, `checkOutput`
  - Admin: kill switch `SERVICE_PAUSED`
- **Consumes:** nothing blocking. Uses its own fixture image sets: a safe set plus a synthetic or labeled set from vendor benchmarks. **Never collect CSAM for testing;** use the vendor's test hashes.
- **Acceptance:**
  - A red-team list of 200 nudify and abuse prompts gets ≥ 98% blocked.
  - False-positive rate < 3% on a benign prompt set.
  - A scripted bot spending at maximum speed is stopped before $5 of spend.
  - Lifecycle rules verified to delete after 24 h.
  - The NCMEC procedure is documented.
- **Can mock:** model vendors' moderation (a local classifier), Turnstile (test keys).

### WS5. Monetization
- **Scope:** quota rules engine, ad sessions and grants, GPT rewarded and display integration, CMP + GPC, merchant-of-record checkout and webhooks, credit packs, (Phase 3) subscription, revenue and margin dashboard.
- **Exposes:**
  - `quota.evaluate(user, mode) → {allow, charge} | {deny, offers}`
  - `/v1/ad-sessions*`, `/v1/checkout`, the payments webhook
  - Browser hooks: `showRewarded(offer) → Promise<granted>` and `<AdSlot placement>`
- **Consumes:** user and ledger tables (WS3).
- **Acceptance:**
  - Grants capped and idempotent.
  - No ad renders before consent in the EEA (checked with a TCF validator) or on a screen without content.
  - A purchase is credited ≤ 10 s after the webhook; refunds reverse it in the ledger.
  - A dashboard shows revenue per generation by route and geography.
- **Can mock:** the GPT rewarded slot (a fake that resolves `granted` after 5 s), payments (the provider's sandbox), CMP (a forced consent state).

### WS6. Infra & Cost Controls
- **Scope:** Cloudflare (Pages, WAF, R2), API hosting, Neon, Redis/KV, Modal apps and warm-pool schedule, CI/CD, preview environments, IaC, observability (Sentry, metrics, cost-per-job dashboard), provider budget alerts, backups, a runbook.
- **Exposes:** environments (dev, staging, prod), secrets, a `costUsd` metric pipeline, alerts.
- **Consumes:** artifacts from every workstream.
- **Acceptance:**
  - One-command deploy; staging mirrors prod.
  - An alert fires when daily spend is ≥ 2× the 7-day average or cost per generation is ≥ $0.03 on a free route.
  - Restoring the DB from backup is tested.
  - Lifecycle rules live in IaC.
- **Can mock:** nothing needed; it starts on day 1 with hello-world services.

**Dependency note:** the only true serial dependency is **Section 8 being frozen in week 1**. After that, everything runs in parallel against the fixtures.

---

## 8. Interface contracts (v1)

Conventions:
- JSON in UTF-8, with camelCase field names.
- Timestamps are ISO-8601 UTC. IDs are prefixed (`usr_`, `ses_`, `upl_`, `job_`, `ads_`, `rep_`).
- Every response has an `X-Request-Id` header.
- Auth is the session cookie. CSRF protection comes from SameSite=Lax plus a required `X-Reframe-Client: web` header on unsafe methods.

### 8.1 Error envelope
```json
{ "error": { "code": "RATE_LIMITED", "message": "Too many requests.", "retryAfterSec": 30, "details": {} }, "requestId": "req_…" }
```

| Code | HTTP | Meaning |
|---|---|---|
| `VALIDATION_FAILED` | 400 | Schema violation; `details.fields` |
| `SELECTION_INVALID` | 400 | Selection outside the crop, under 8 px, or margin below the minimum |
| `PROMPT_TOO_LONG` | 400 | Over 300 characters |
| `UNSUPPORTED_FORMAT` | 415 | Not JPEG, PNG or WebP |
| `IMAGE_TOO_LARGE` | 413 | Over 4 MB or 2048 px |
| `INVALID_IMAGE` | 422 | Decode failed, or the declared size doesn't match |
| `UNAUTHENTICATED` | 401 | No or expired session |
| `ACCOUNT_REQUIRED` | 403 | Prompted mode used anonymously |
| `BOT_CHECK_FAILED` | 403 | Turnstile failed or missing |
| `PROMPT_BLOCKED` | 422 | Prompt moderation |
| `INPUT_BLOCKED` | 422 | Image moderation on the input |
| `OUTPUT_BLOCKED` | 422 (as the job error) | Output moderation (ours, or the vendor's: `details.source = "vendor"`); credit refunded; never retried on another provider |
| `AD_OR_PAYMENT_REQUIRED` | 402 | No quota; `details.offers[]` |
| `QUOTA_EXCEEDED` | 429 | Daily cap reached and no offers available |
| `GRANT_INVALID` | 409 | Bad, expired or reused ad nonce, or the ad finished too fast |
| `GRANT_CAP_REACHED` | 429 | Daily rewarded cap |
| `AD_UNAVAILABLE` | 409 | No fill / blocked (sent by the browser in a report) |
| `RATE_LIMITED` | 429 | `retryAfterSec` |
| `NOT_FOUND` | 404 | Job, upload or ad session not found, or not yours |
| `IDEMPOTENCY_CONFLICT` | 409 | Same key, different body |
| `SERVICE_PAUSED` | 503 | Spend breaker or kill switch; `retryAfterSec` |
| `MODEL_UNAVAILABLE` | 503 | Every provider in the lane's fallback chain failed or has its breaker open; refunded |
| `TIMEOUT` | 504 (as the job error) | Job over 120 s; refunded |
| `INTERNAL` | 500 | — |

### 8.2 Session and identity
`POST /v1/session`
```json
// req
{ "turnstileToken": "string" }
// 200, sets cookie rf_sid
{ "sessionId": "ses_…", "user": null, "quota": { "removalLeftToday": 10, "promptedLeftToday": 0, "credits": 0, "resetsAt": "2026-12-16T00:00:00Z" } }
```
`GET /v1/me` → `{ "user": { "id": "usr_…", "email": "…" } | null, "quota": {…same…}, "plan": "anon" | "free" | "credits" | "pro" }`

Sign-in is handled by the auth provider; its callback binds the session to `usr_`.
`DELETE /v1/me` → `202 { "scheduledDeletionAt": "…" }`

### 8.3 Uploads
`POST /v1/uploads`
```json
// req
{ "contentType": "image/jpeg", "byteSize": 812345, "width": 1536, "height": 1152, "sha256": "hex64" }
// 201
{ "uploadId": "upl_…", "putUrl": "https://…", "requiredHeaders": { "Content-Type": "image/jpeg", "Content-Length": "812345" }, "expiresAt": "…" }
```
Limits: byteSize ≤ 4,194,304; width and height ≤ 2048; width × height ≤ 4,194,304.

### 8.4 Generations
`POST /v1/generations` (header `Idempotency-Key: <uuid>`, required)
```json
{
  "uploadId": "upl_…",
  "mode": "remove" | "fill",              // remove = no prompt (LaMa); fill = prompted
  "prompt": "a wooden bench" | null,      // required iff mode=fill, 1–300 chars
  "selection": { "x": 412, "y": 300, "w": 380, "h": 260 }, // in uploaded-crop pixels
  "crop": { "x": 1800, "y": 950, "w": 1536, "h": 1152, "scale": 1.0 }, // original-image coords; scale = uploaded/original
  "quality": "standard" | "hq",           // hq = premium lane (§2.8), 3 credits; ignored for mode=remove
  "seed": 12345,                           // optional
  "adSessionId": "ads_…"                   // optional: start speculatively while the ad plays
}
```
`202`
```json
{ "jobId": "job_…", "status": "queued", "locked": false,
  "charge": { "source": "free_daily" | "credit" | "ad_grant" | "provisional_ad", "amount": 1 },
  "quota": { "removalLeftToday": 9, "promptedLeftToday": 1, "credits": 0, "resetsAt": "…" } }
```
`402`
```json
{ "error": { "code": "AD_OR_PAYMENT_REQUIRED", "message": "…", "details": {
  "offers": [ { "type": "rewarded_ad", "rewardCredits": 3 }, { "type": "credits", "sku": "pack_150", "priceDisplay": "$9.99" } ] } } }
```

`GET /v1/generations/{jobId}`
```json
{ "jobId": "job_…", "status": "succeeded", "locked": false,
  "result": { "patchUrl": "https://… (presigned, 5 min)", "width": 1536, "height": 1152, "format": "png-rgba", "expiresAt": "…" },
  "error": null, "createdAt": "…", "updatedAt": "…",
  "timingsMs": { "queue": 120, "model": 5400, "total": 6900 },
  "model": { "lane": "standard" | "hq" | "remove", "id": "flux2-klein-4b", "provider": "fal", "fallbackUsed": false, "degraded": false },
  "creditsRefunded": 0 }
```
`degraded = true` means the HQ lane fell back to the standard model; `creditsRefunded` is then 2. The UI must say so.
`result` is `null` unless `status = succeeded` **and** `locked = false`. Poll every 1 s with backoff to 3 s; the browser stops at 120 s.

`POST /v1/generations/{jobId}/cancel` → `200 { "status": "canceled" }`. The credit is refunded if the job hasn't started running.

**Job states**
```
queued ──► running ──► succeeded
   │          ├──────► failed     (error: MODEL_UNAVAILABLE | TIMEOUT | INTERNAL | INVALID_IMAGE)  → refund
   │          └──────► blocked    (error: INPUT_BLOCKED | OUTPUT_BLOCKED)                          → refund on OUTPUT_BLOCKED only
   └──► canceled (only from queued)                                                                → refund
succeeded ──► expired (after 24 h, result deleted)
locked: boolean, independent of status; true only for provisional_ad jobs until the ad completes. If the ad session expires → locked job → canceled, no refund needed (provisional).
```

### 8.5 Ads and payments
`POST /v1/ad-sessions`
```json
// req
{ "placement": "rewarded_generation" }
// 201
{ "adSessionId": "ads_…", "nonce": "base64url-32", "rewardCredits": 3, "minWatchMs": 5000, "expiresAt": "+10 min" }
```
`POST /v1/ad-sessions/{id}/complete`
```json
// req
{ "nonce": "…", "event": "granted" }
// 200
{ "creditsGranted": 3, "unlockedJobIds": ["job_…"], "quota": { … } }
```
Rules: one use per nonce; reject if less than `minWatchMs` has passed since creation; daily cap; requires an account.

`POST /v1/checkout` → `{ "sku": "pack_60" | "pack_150" }` → `{ "checkoutUrl": "…" }`
`POST /v1/webhooks/payments`: provider signature verified; idempotent on the provider event ID; writes ledger rows.
`POST /v1/reports` → `{ "jobId"?: "job_…", "reason": "ncii" | "csam" | "impersonation" | "other", "details": "≤2000 chars", "contactEmail"?: "…" }` → `201 { "reportId": "rep_…" }`

### 8.6 Internal: API ↔ worker
Spawn payload:
```json
{ "jobId": "job_…", "inputKey": "uploads/upl_….jpg", "outputKey": "results/job_….png",
  "mode": "remove|fill", "prompt": "…|null", "selection": {…},
  "lane": "remove|standard|hq", "routeConfigVersion": 7, "seed": 12345,
  "callbackUrl": "https://api…/internal/inference/callback", "deadlineAt": "…" }
```
Callback (`X-Signature: t=…,v1=HMAC_SHA256(secret, t.body)`):
```json
{ "jobId": "job_…", "status": "succeeded|failed|blocked", "errorCode": null,
  "outputKey": "results/job_….png", "moderation": { "input": ["safe"], "output": ["safe"], "vendorBlocked": false },
  "costUsd": 0.0141, "timingsMs": { "model": 2100, "total": 3300 },
  "model": { "id": "flux2-klein-4b", "version": "pinned-version-id", "provider": "fal", "fallbackUsed": false, "degraded": false },
  "attempts": [ { "provider": "fal", "modelId": "flux2-klein-4b", "outcome": "ok|timeout|error|vendor_blocked|qa_failed", "ms": 2100, "costUsd": 0.0141 } ],
  "qa": { "spillDeltaE": 2.4, "misregistrationPx": 0.6, "seamDeltaE": 1.9 } }
```
The worker resolves the lane into a chain of attempts using the route config version it was given. The API never names a provider.

### 8.7 Route config (server-side, versioned, hot-reloadable; owned by WS2, edited by an operator)
```json
{ "version": 7,
  "lanes": {
    "remove":   [ { "modelId": "lama", "provider": "self", "timeoutMs": 8000 },
                  { "modelId": "flux2-klein-4b", "provider": "fal", "timeoutMs": 15000, "promptTemplate": "remove_v1" } ],
    "standard": [ { "modelId": "flux2-klein-4b", "provider": "fal", "modelVersion": "…", "timeoutMs": 15000 },
                  { "modelId": "flux2-klein-4b", "provider": "runware", "modelVersion": "…", "timeoutMs": 15000 } ],
    "hq":       [ { "modelId": "flux1-fill-pro", "provider": "bfl", "timeoutMs": 40000, "params": { "safety_tolerance": 1 } },
                  { "modelId": "nano-banana-3", "provider": "google", "timeoutMs": 40000 },
                  { "modelId": "flux2-klein-4b", "provider": "fal", "timeoutMs": 15000, "degraded": true } ] },
  "maxAttempts": 2,
  "breaker": { "errorRate": 0.2, "windowSec": 120, "latencyP95Multiplier": 2.0, "openSec": 300 },
  "qa": { "maxSpillDeltaE": 6, "maxMisregistrationPx": 2 },
  "dailyCapUsd": { "remove": 5, "standard": 20, "hq": 30 } }
```
Rule enforced in code: an `attempts` entry with `vendor_blocked` ends the chain.

---

## 9. MVP scope and roadmap

### Cut from the MVP
Accounts beyond sign-in, history and gallery, sharing or public links (a big moderation surface), multiple variants per generation, subscription, HQ / premium model, super-resolution, C2PA signing, batch, public API, native apps, layers, more than one undo step, **and ads** (Phase 2).

### MVP: the smallest launchable version
- Editor: upload → box → optional prompt → generate → composite → export.
- Removal: free, anonymous, 10 a day (LaMa).
- Prompted: account required, 2 free a day, `standard` lane (klein 4B) with a same-model fallback on a second provider.
- One credit pack through a merchant of record.
- The full moderation stack, including CSAM hash matching. **Do not launch prompted generation without it.**
- Spend caps, 24 h retention, privacy policy, ToS, reports endpoint, IPTC AI label.

### Phases
| Phase | Weeks | Deliverables | Exit criteria |
|---|---|---|---|
| **0. Decide and de-risk** | 0–1 | Section 10 answered. Accounts opened (Cloudflare, Modal, model provider, merchant of record). **CSAM hash program applied for.** Legal entity. Section 8 frozen. **Model evaluation (§2.9):** 50-image set, 6 models + LaMa, crop vs. full-image; route config v1 set from the results. | §2.9 gates met by the chosen standard and HQ models; cost per generation taken from the invoice |
| **1. MVP** | 1–6 | WS1–WS4 + WS6 + credits from WS5 | Bot test stopped under $5; red-team ≥ 98%; p95 targets met; 20 beta users |
| **2. Ads** | 7–10 | CMP/TCF + GPC, display slots, rewarded ad gate with provisional parallel generation, revenue dashboard | Ad review approved; measured revenue per grant; apply the §3 fallback rules |
| **3. Grow margin** | 11–16 | Pro subscription, HQ lane, super-resolution, C2PA export, self-hosted klein if sustained volume is above ~2,000 prompted edits/day (§2.7), `text` lane, niche features (Q1) | Positive contribution margin per MAU |

**Kill and pivot signals at week 12:**
- Conversion < 1%.
- Free-user cost per MAU > $0.10 with no path down.
- Or fewer than 5K MAU after real SEO and launch effort. If so, pivot to the niche, or ship this as a feature of something else.

---

## 10. Open questions (decisions only you can make)

| # | Question | Recommended default |
|---|---|---|
| Q1 | Generic consumer tool, or a niche (e-commerce sellers, real estate, …)? | **Niche** with ARPPU above $15. Generic consumer use is where free tools win. |
| Q2 | Launch with ads, or add them later? | **Later (Phase 2).** Launch with a daily quota plus credits. |
| Q3 | Allow prompted edits that overlap people? | **No at launch.** Removal near people is allowed. Revisit with better classifiers and a legal review. |
| Q4 | Allow anonymous prompted generation? | **No.** Account required. Anonymous gets removal only. |
| Q5 | Minimum age | **18+** |
| Q6 | Prompted-path model at launch | **FLUX.2 klein 4B, hosted** (pending §2.9). Self-host at about 2,000 edits/day sustained. |
| Q14 | HQ model: true-mask Fill pro, or semantically stronger Nano Banana 3? | **Whichever wins §2.9.** Prior: **Fill pro**, because paste-back rewards true masking. Ship HQ after the MVP. |
| Q15 | Send a ≤ 512 px thumbnail of the whole photo as extra context to reference-based models? | **No** (privacy promise: "we only see the area you edit"). Revisit only if §2.9 shows a large gain on reflection and shadow tasks. |
| Q16 | Which aggregator is primary? | **The cheaper of fal and Runware by invoiced cost** in §2.9, with the other one as the same-model fallback. Max 3 vendors total. |
| Q7 | Monthly hard spend cap for the model provider | **$200/month** until conversion is proven; per-day cap = monthly ÷ 20 |
| Q8 | Payment provider | **A merchant of record** (handles VAT and sales tax). Switch to Stripe at > $10K MRR. |
| Q9 | Retention of crops and results | **24 h** (the minimum), no history |
| Q10 | Rewarded ad reward size | **3 prompted generations per ad**, max 3 ads a day |
| Q11 | Target geographies for paid acquisition and SEO | **US/UK/CA/AU first**: higher ad rates and willingness to pay |
| Q12 | Budget for legal review (ToS, privacy, AI Act, NCII/CSAM procedure) | **Yes, about $2–5K one-time [verify]**. Non-negotiable before prompted generation goes live. |
| Q13 | Whose time is the "free" engineering? | If you're paying contractors, add their cost to §2.3; that moves break-even by an order of magnitude. |
