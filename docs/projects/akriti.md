# aKriti

**One page. Updated 2026-12-01. Open Source (Apache-2.0).** Detail: [master spec](../master-spec-2026-11.md) §5, [restoration contract](../../specs/restoration-contract.md), [Kriti reasoning module](../akriti-kriti-reasoning-action-module.md). Characters: [brand and friends](../brand-and-friends.md).

## What it is
aKriti is an **open-source (Apache-2.0), multi-tier Vision-Language Model (VLM)** with **Kriti** (a thinking/reasoning layer) and **7 logical visual-evidence stages**—built to read, ground, restore, and reason over complex documents, stamps, tables, charts, and Indian court filings from low-compute edge devices (including LibreOffice) up to large compute servers.

## Who it is for
Document workers, LibreOffice/Collabora users, DOKEY (reading rent agreements & bills), registries, banks, and **Vinti** (court case-complexity segregation and evidence verification).

## How it works

1. **Pluggable VLM + Adaptive Compute Routing.** Permissive open-weight backbones (chosen by bake-off across **Gemma 4 `E2B`/`E4B`/`12B`** [native audio+vision, Apache-2.0], `Xiaomi-Lens-0` / `Qwen3.5-4B`, `Qwen3.8-27B` / `DaisyRose-27B`, `Gemma 4 26B-A4B`, `Xiaomi-OCR-0`, and `PaddleOCR-VL`—noting `Qwen4-Max` shipped API-only on Nov 16, 2026) sit behind the canonical `aKritiDoc` contract. Fast/low-compute paths handle clean digital pages; **Active Vision Transformer (aViT) foveated tokenization** zooms high-resolution vision tokens onto dense text, stamps, matras, or handwriting while preserving peripheral page context in a persistent spatial memory canvas.
2. **Kriti (Thinking & Grounded Reasoning).** Adapts its thinking budget per task: zero thinking tokens on simple traffic challans or clean bills; deep structured reasoning for cross-page contradictions, grounded Q&A, chart/table analysis, and LibreOffice edit patches—including **thinking with visual latents** (`<|mask|>` inside `<think>` traces, as in Xiaomi-Lens-0) so Kriti points to exact page regions while reasoning.
3. **7 Logical Visual-Evidence Stages (Not 7 Separate Heavy Models).** Executed through one shared VLM pass plus deterministic Rust checks so latency and RAM stay flat: *Kagaz* (page/layer diff), *Rekha* (layout/tables/reading order), *Mohar* (stamps/seals/signatures + Beer–Lambert ink isolation), *Bindu* (Devanagari/numeral rival margins), *Phoolu* (dates/sections/amount sums), *Uljhan* (doubtful-span gating), and *Kriti* (grounded reasoning & guidance).
4. **2-Tier Non-Destructive Restoration (Page or Selected Region).** Original scans remain immutable evidence; derived artifacts track full provenance (`input_hash`, `output_hash`). Generative/diffusion super-resolution is **excluded** so hallucinated pixels never enter court or agreement workflows:
   - *Tier 1 (Deterministic CPU, default):* Beer–Lambert red-stamp ink separation, Fast Radon deskew, dewarp, shadow removal, adaptive contrast.
   - *Tier 2 (Non-generative Crop SR):* lightweight 2×–4× pixel upscaler on blurry regions/matras, accepted only if entity/sum verification holds.
5. **Two-Zone Determinism Boundary (`lipi` Art. 9 & 22).** Neural VLM proposals run in Zone 2 (floating-point GPU/NPU/CPU allowed) and cross into Zone 1 (`lipi-core` integer verifier & signed SHA-256/Ed25519 receipts) only after canonical normalization with pinned `model_id`, `adapter_hash`, `input_hash`, and `output_hash`. Acceptance always happens at the court or owner node.
6. **Dual-Mode Workbench (Reused in Vinti).** Compact Table Mode (speed) + Visual-Crop Review Cards (accuracy with Bindu rivals and Accept/Edit/Reject) + `Blocks / Markdown / Tables / JSON / Kriti Ask / Review`. Vinti reuses the exact viewer and swaps only the right-hand court panel (plain formal labels, no mascots).

## Locked 2026-12-04 Architecture Direction ("Speedy Gonzales" Server-First)

- **Primary Backbone & #1 Challenger:** **Gemma 4 `26B-A4B`** (Apache-2.0, ~3.8B active MoE, 550M ViT with native `70–1120` adaptive visual token budgets, 256K `p-RoPE` context, 140+ languages; `Gemma 4 31B` dense as optional heavy-server upgrade) remains the primary Indian-court base to avoid Chinese-weight procurement friction and keep RAM near ~26B. **`Qwen4-35B-A3B`** (Apache-2.0, ~35B/3.8B active MoE + 20.5B PLE n-gram table, 1M native context, multimodal) is logged as our #1 head-to-head benchmark challenger on the 60-page real Indian court scan eval and for commercial 1M-context dossiers.
- **Coarse-to-Fine Foveated + `Lens-0` Grounding + Shared ViT Cache:** Pass 1 runs the full page at `70–140` tokens + `System-One Jev` router (`0` decode steps) to locate target regions; Pass 2 crops `(x1, y1, x2, y2)` at full resolution through the 550M ViT + `Lens-0` `V⁰` mask decoder and maps `<|mask|>` back to page pixels. Cache frozen ViT embeddings across multi-turn PDF chat (`MiniMax-M4` Shared Vision Encoder pattern).
- **Voice-on-VLM Bridge (No Longer Forced Into 4B):** `Salesforce SOV-Omni-1-Mini` (Apache-2.0) proved you can bolt a rank-8 Whisper LoRA + audio projector + per-turn reasoning router onto frozen `Gemma 4 31B` with ~150K speech examples without hurting text/vision; `Haru-122B-A10B-Preview` proved 3-stream 133 ms MeanFlow full-duplex scales to MoE. So `aKriti` stays on `Gemma 4 26B-A4B` today, and Indic speech input (`SOV-Omni` recipe) or full-duplex `Shruti` (`Haru` recipe) bolts on cleanly later.
- **Interactive UI (ChatGPT + `datalab.to` style) & `lipi` Constitution v0.6:** Attach images, multi-page PDFs, DOCX, or XLSX (extracting embedded images/charts/tables), click any stamp/chart/text span, and query with pixel-grounded answers. Enforces Art. 30 across all five repos: 8 game-feel UX rules, 4 formal invariants (including **no `vacuously true` verification passes**), and 10 core systems practices (explicit state machines, local-first, versioned schemas, control/data plane, preemptive pluralization).
- **Data, Verifier & Training Loop:** Colab A100 credits for Stage 1–2 (`60-page` real Indian court scan eval set, `AIKosh` datasets checked per-license, `SynthVision` rank-64 LoRA + `PocketRL` 84%-less-VRAM RLVR with `MiniMax-M4` joint reasoning+turn penalty `C_max < 1`, `MiniMax-M4` **Mill Mechanical Gate** for verifier quality, `AutoFA` failure detectors). `Chariot Indic Shift` (Apache-2.0) reserved for future from-scratch small Indic models.

## Compute Tiers (3 Standardized Tiers)

| Tier | Where it runs | Architecture focus |
|---|---|---|
| **Edge / Small** | LibreOffice, Collabora, FilterTube, phones, old court laptops | Quantized compact VLM (**Gemma 4 `E2B`/`E4B`** or compact Qwen3.5 + INT4/INT8 LLM + FP16 mask decoder + 8-bit KV cache), `Olmicro`-style 4:1 Gated DeltaNet + NoPE long-context candidate (1.55 GiB KV at 65K tokens), aViT foveated canvas, Tier 1 deterministic restoration |
| **Balanced / Desktop** | Local Mac / RTX workstation, DOKEY document ingestion | Unified VLM+Audio (**Gemma 4 `E4B`/`12B`** encoder-free or `Xiaomi-Lens-0` / `Qwen3.5-4B` class—decided by 1-day Indic bake-off) + `Clipstral` 1.24B retrieval + our own System-One Jev head + Tier 2 non-generative crop SR |
| **Accurate / Server** | Vinti district/state court nodes, complex multi-page dossiers | Full VLM + Server Kriti (`Qwen3.8-27B` / `DaisyRose-27B` or `Gemma 4 26B-A4B`, Miles-style async RL on ~1,200 curated verifier-checked tasks) + independent multi-reader verification. *(Cloud/offline teacher only: `Amazon-FMR/Ergo` 1.1T/55B active—text-only, 626 GB MXFP4, too heavy for local/court boxes.)* |

## ΔX Engineering Levers (Updated 2026-12-02)

- **Unified Local Backbone Bake-Off (`Gemma 4 E2B/E4B/12B` vs `Qwen3.5-4B`):** Because `Qwen4-Max` launched API-only, **Gemma 4 (`E2B`/`E4B`/`12B`, Apache-2.0)** is now the primary unified VLM+Audio candidate (encoder-free unified `12B` runs in 16 GB unified memory with MTP drafters; `26B-A4B`/`31B` are text+vision only). Run a 1-day Hindi/Hinglish token-fertility and real-scan OCR bake-off against `Qwen3.5-4B` before locking the local tokenizer, while keeping `lipi-core` strictly UTF-8 model-agnostic.
- **Our Own Cross-Modal System-One Jev (`0 Decode Steps`, Apache-2.0 Clean):** Generalize the [DuplexJev](https://arxiv.org/abs/2610.02638) pattern into our own unified single-forward-pass decision head across *all* modalities: (1) **aKriti page triage** (clean digital vs blurry scan vs red-stamp overlap vs handwritten/abstain before spending autoregressive tokens), (2) **Shruti voice turn-taking & barge-in**, and (3) **Voice-to-Mask** (raw speech + visual patches → `<|mask|>` pixel mask in one pass without ASR→text decoding). Never use DuplexJev's CC BY-NC `-Para`/`-Emotion` weights.
- **Active Vision Transformers (`aViTs`, MIT, Nov 2026):** Adapt permissive pretrained ViTs (e.g., SigLIP 2) with foveated multi-fixation glimpses + a persistent spatial memory canvas (22h on 1 GPU, up to 10× fewer FLOPs, 37 fps on iPhone 13) so `aKriti` zooms (`zoom=2`) onto stamps, matras, and tables while preserving global peripheral page layout.
- **Xiaomi-Lens-0 Pixel Grounding & Visual-Latent Thinking (`xiaomi-research/Xiaomi-Lens-0`, Apache-2.0):** Reads the vision encoder patch grid `V⁰` *before* the spatial merger and runs a tiny mask decoder (1 Transformer layer, 2 linear projections, 2 transposed-conv upsampling layers) to emit `<bbox>[x1, y1, x2, y2]</bbox><mask><|mask|></mask>` both in final answers and inside `<think>` traces. We adopt a **One Base + Swappable Domain Adapters** strategy (`aKriti-Base`, `aKriti-Courts`, `aKriti-DOKEY`, `aKriti-LibreOffice`), keeping the mask decoder and vision projector in FP16/BF16 while quantizing the LLM backbone.
- **NVIDIA AutoFA Eval & Failure-Mode Detectors (Apache-2.0 code, Nov 2026):** Run top-down failure taxonomy + bottom-up trace mining on failed Indian court-scan and Hinglish eval rollouts to auto-generate reusable Python regression detectors—specifically targeting silent abstention failures (like `answer_convention_overrides_evidence`).
- **Plato's Key Orthogonal Rotations (Warm-Start Diagnostic Only):** Stanford Hazy Research's closed-form orthogonal rotation transfers representations across models at 41% median (vs 0.6–2.2% control, dropping to 4.5% if layers are picked by cosine/CKA). Never ship raw zero-training rotations in court/dictation apps; use strictly as a cheap warm-start initializer and mid-layer bus diagnostic before adapter fine-tuning.
- **Server Kriti & High-Signal RL (`RadixArk/DaisyRose-27B` & Miles Async RL, Nov 2026):** `DaisyRose-27B` (`Qwen3.8-27B`) doubled Terminal-Bench 4.1 pass@1 (5.6% → 12.0%) using open-source **Miles** async RL on just **1,200 curated long-horizon tasks** (up to 1M-token sessions).
- **Hybrid Recurrent Long-Context for Edge (`Ai2 Olmicro`, Nov 2026):** Olmicro's 4:1 hybrid (80% Gated DeltaNet + 20% full attention, **zero positional encodings / NoPE**) uses only **1.55 GiB** context memory at 65,536 tokens vs **7.50 GiB** for all-attention (79% less) and needs no RoPE rescaling.
- **Mistral Multimodal Embed / Clipstral (`mistralai/Mistral-Multimodal-Embed-1B`, 1.24B, Apache-2.0):** Native-resolution multilingual image/video/text retrieval (59.7 R@1 on 36-lang XM3600) for 300-page Vinti dossiers and DOKEY photo/video search.
- **Harness Adapters for Kriti (`TRL AsyncGRPOTrainer` + `OpenEnv` + `safeagents`, Nov 2026):** Train lightweight RL LoRA adapters inside our real shipping harnesses (+16–25 pts pass@1, 53–73% fewer tool calls; near-orthogonal LoRAs merge at weight `½`).
- **10KILOMIND Edge Memory-Bandwidth Levers (Nov 2026):** Apply **8-bit per-head KV cache** (4× less KV traffic), **precomputed system-prompt KV cache + prefill-while-typing**, and **vocabulary output-head pruning** (~39% fewer output-layer reads).
- **Lossless Speculative Document Decoding & Optical Context Compression:** CPU/PDF-text drafter verified in one parallel VLM pass (3–5× speedup), plus DeepSeek-OCR-style optical compression (~64–100 tokens/page) for 300-page dossiers.
- **Classical Math Deltas (Zero-Hallucination Speedups):** Beer–Lambert color deconvolution (<1 ms CPU red-stamp separation) and Fast Radon Transform on Devanagari's *shirorekha* headline bar.
- **Optional Diagram/SVG Plugin (Non-Court Only):** `baidu/Unlimited-SVG` (MIT, 3.3B MoE / 0.5B active) as an optional LibreOffice/DOKEY diagram-to-SVG helper, never for court evidence restoration.

## R&D Backlog (Deferred — Post-v1)
Explicitly parked until Stage 1 (`aKritiDoc` + `lipi-core` + `aKriti-Base` 4B) ships and passes real-scan benchmarks:
- **Cartesia H-Net byte-level dynamic chunking:** Tokenizer-free Indic matra chunking research track.
- **e-means glyph clustering:** Repeated old-font glyph deduplication across 300-page dossiers.
- **BITCOS / ternary x86 AVX-512 & 25% MoE expert pruning:** Hardware-specific extreme edge quantization.

## What is new

| New thing | Why it matters |
|---|---|
| The same verdict on every computer | A court and a litigant can check each other |
| A stated error rate for accepted text | "At most 1% wrong" is a promise you can test |
| Simple ink counts as a check, with no neural network | In a first test they separated 13 of 21 look-alike pairs in four fonts |
| It says what it cannot see | Identical-looking letters and deliberate swaps are declared outside the verdict |
| The first test set of Indian court pages | None exists |

## What it cannot read
- **Handwriting, Urdu, Kaithi and Modi script.** As designed, aKriti reads printed Devanagari and Latin. Anything else is marked "found, not read" and goes to a person.
- **Stamps, seals, signatures and thumbprints** are one class: ink that is not text, present here. aKriti does not say whose they are.
- **Is a paper genuine?** Three strengths only: a digital signature checked offline; a look-up in the issuer's system, marked "seen"; or ink alone, which proves nothing about the source.

## What it does not promise
A dishonest drafter that tries many look-alike swaps can get one through. Invented and dropped text is caught; honest errors are bounded.

## What we write ourselves
The deterministic `lipi-core` verifier, the 7 logical visual-evidence stages, the scorecard, the `aKritiDoc` bundle format, the Rust service, the workbench, and the LibreOffice C++ integration.

**Permissive open weights (Art. 20):** Open-weight VLMs, embeddings, and reasoning backbones (Apache-2.0, MIT, OpenMDW-1.1) are permitted behind `aKritiDoc`, while the Zone 1 verifier and receipts remain 100% deterministic Rust owned by us.

**Initial OCR/VLM benchmark candidates (chosen by measurement on real Indian scans):**

| Candidate | Size | For | Against |
|---|---|---|---|
| PaddleOCR-VL 1.6 | 0.9B | the only one with a published Devanagari language list | its Hindi token cost is unmeasured |
| Xiaomi-OCR-0 | 0.8B | built on a tokenizer that costs about half as many tokens for Hindi | no published Hindi results |
| A small Qwen3.5 vision model | 0.8B and up | same cheaper tokenizer; general purpose | not trained for documents |

The choice will be recorded with licence, version and hash.

Three more reference points for printed Devanagari, read on 2026-11-17 (makers' own figures):

| Reader | Size | Printed Hindi | Notes |
|---|---|---|---|
| PaddleOCR PP-OCRv5 Devanagari | 7.5 MB | 84.96% | Tiny and open. The newer version dropped Devanagari |
| Bodhan and AI4Bharat IndicOCR | 1.8 GB | 96.0 | Needs a graphics card. Its licence has share-alike terms, so it is a bar to beat, not a candidate |
| Surya OCR 2 | 1.4 GB | 90.3 | Its licence restricts use |

The gap between 85% at 7.5 MB and 96% at 1.8 GB is where a small reader with an exact check can stand. One paper found that scores on rendered text do not carry to real scans (one reader fell from 93.6 to 58.3), so we test on real scans only. No shared test set exists for stamps over text; our 60-page set would be the first.


## What Mirage teaches (read in detail on 2026-11-23)
Mirage is Cactus Compute's 22 MB model that turns a photo into a record: boxes, masks, read text and relations. Devansh asked for it to be read in detail. Full report: `LOCAL_DOCS/claude-finalization-2026-11-01/evidence/study-mirage-2026-11-23.md`.

**What it is.** Five small parts and plain code that joins their results: an encoder, a head that finds boxes, a head that makes masks, a separate reader for text crops, and a small decoder that only writes names and relations and points to boxes. The decoder never writes coordinates or text.

**What it is not.** It is not a document reader, and its weights are not a candidate for aKriti.
- Its reader is Latin-only. Its only scores are about 80% of words right, on cropped street signs. It dropped accents in a user's test (0 of 18) and read other scripts as Latin letters without refusing.
- It has no numbers for pages, forms or handwriting. It keeps at most 32 text regions per image.
- Its training data is not disclosed, and the engine's source is private.
- It has no checking step. It accepts its own reading.

**What aKriti takes, written by us in Rust** (Claude's proposals):

| Idea | Use in aKriti |
|---|---|
| A page record of regions with ids; every value points to a region | aKriti's page record. Boxes are whole pixels of the scan. Each value also says who produced it and whether the check accepted it |
| A draft may only point to a region that exists | "Every value carries its evidence", enforced while the draft is written |
| Geometry from a head, text from a reader on full-size crops, joining by plain code | The exact check sits between reading and joining |
| Each step of the line reader sits at a known column of the image | The ink for each akshara, which is what the checker compares |
| Keep the top few readings at each step, not only the best | The checker gets candidates, and a way to say "none fits" |
| "None of these" is always one of the choices | The model's side of "send it to a person" |
| A mixing step made only of additions and subtractions (Walsh-Hadamard) | Exact in whole numbers, so it suits the small tier. Its accuracy cost must be measured |
| A cheap mask per stamp | Tells stamp ink from the text under it. Untested |

**What this opens.** A Devanagari line reader of our own, a few million weights, trained on rendered lines and tested only on real scans. It would be the small tier's drafter, with no borrowed weights. It needs a taller input than Mirage's 48 pixels, so that matras and dots survive. Training it is about one to three days on one rented graphics card. The line model was already planned for the checker (A2.2); the new rows are A1.7 and A2.8 to A2.10. Borrowed weights stay the first choice for the accurate tier until ours measures better.

The other paper called Mirage (arXiv 2506.17218) is unrelated work on large models and has no use here.

## Ideas noted on 2026-11-22
- **A learned score may only advise.** It can order candidates or say "stop refining". Accept or reject stays an exact whole-number check that anyone can replay.
- **Judge the drafter by calibration:** when it says 90%, it should be right 90% of the time.
- **Land papers:** the parcel number (ULPIN, 14 digits), khasra and khata numbers become checked fields, if land pages turn up in the test set. Many land papers are handwritten or in scripts aKriti cannot read, so those stay "found, not read".
- **Flattening curled pages** uses text-line cues, not a general depth model.
- **The screens stay as pages in the browser** (arch-0009). A native Rust app drawn on the graphics card was studied (Quiet.md): it needs newer graphics drivers than old court laptops have. Its way of measuring speed is worth copying.

- **LocateAnything-3B (NVIDIA, read 2026-11-24):** a 3-billion-weight model that finds boxes from a typed request. Its weights are not usable (research licence, graphics card only). Its tricks are kept and moved to our size: teach the reader that some crops hold nothing (A2.13), and score box finders at a strict overlap (A7.6).
- **gpui (Zed, read 2026-11-24):** a Rust screen framework drawn on the graphics card. The framework is not used; screens stay pages in the browser. Its habits are kept: build only what is on screen, and test the speed of every key (A6.7, A6.8).

## When the check rejects a line (added 2026-11-23)
Three things can be tried before a person is asked: run the model's shared middle again, read the line at twice the size, or send it to the accurate tier. Experiment A2.11 measures which recovers the most lines per second without accepting more wrong ones. The trigger is the exact check, never the model's own confidence, and the number of passes is written into the line's record, so a replay gives the same result. The idea of running layers again comes from Thinking Machines' Inkling models; the combination with an exact check was not found published.

## What LiteParse and OCRia-nano-1 teach (read 2026-11-24)
Reports: `study-liteparse-2026-11-24.md`, `study-ocria-nano-2026-11-24.md`.

**What they are.** LiteParse is LlamaIndex's open document parser, in Rust. OCRia-nano-1, released 2026-11-23, is seven small networks, 8.1 million weights in all, that run inside it on one processor core. It is the same kind of thing as aKriti's small tier, made for Latin first. It shows that a reader this small can work. We still build our own, and use none of theirs.

**What they are not.** They do not check. LiteParse trusts a PDF's own text unless a statistic flags it, and paints that text white before reading the page, so the pixels can never disagree. OCRia-nano-1 has no "cannot read", drops some text without saying so, and publishes no score for any Indian script. Its list of characters for Hindi has no joiner characters and no ₹. Every score is the maker's own. Its weights may not be used in a competing reader, and we do not use them.

| What we take, in our own code | Row |
|---|---|
| A model that only names the lines we already cut cannot invent text. In their own test this part gave the gain, not the reader | A3.13 |
| A reader built only from convolutions is the easiest to run in whole numbers. Untested on Devanagari | A2.12 |
| Judge each font's map before trusting its text; know an old font by its glyph shapes | A3.10, A7.1 |
| A hidden text layer over a scan is another program's guess, not a second witness | A3.11 |
| Reading order by cutting the page at its empty bands | A3.12 |
| Score by whole lines and by the worst page, not only by characters | A1.9 |

**Where we can do better.** The text layer and the pixels are two readings of one page. aKriti checks one against the other, value by value (A3.3), and counts every patch of ink as claimed or unclaimed (A3.8). Neither project does either.

**Open decision: who opens the PDF.** Inside LibreOffice, its own PDF import does. Outside it, aKriti's first version takes page images only. Writing our own PDF reader is not planned.

## What Patram 1.5 teaches (read 2026-11-26)
Report: `study-patram-1-5-2026-11-26.md`. Devansh's ruling: its weights are not used in any tier. It is read to check our ideas and to find what we are missing.

**Where it comes from.** It is a fine-tune, not a model trained from nothing. Its parts are Google's SigLIP 2 image encoder and the Allen Institute's Olmo-3-7B language model, and its weight count equals the Allen Institute's Molmo2-O-7B exactly. Its training data is not disclosed. There is no paper.

**What it does not have.** No positions: it "carries no coordinates". No Hindi score: every test was run by its makers, on English items. Nothing outside the model checks its "I don't know", and on an outside test of made-up answers it ranks 14th of 21. Its abstention examples are illustrations written by hand, which the blog states.

| What we were missing | Row |
|---|---|
| Trap pages that test honesty, with the wrong answer written down | A1.10 |
| A reason on every held-back value, with the best guess kept beside it | A4.5 |
| Tick boxes and blank fields as three clear answers | A3.14 |
| How readable a region is, measured in plain code | A3.15 |
| Tables as rows, columns and merged cells | A3.16 |
| Asking for one part of a page | A7.10 |
| Overlapping windows where each overlap has one owner | A2.14 |
| Features from two depths, so small marks survive | A2.15 |

**Boundary note:** Kriti handles open Q&A, charts, and cross-page reasoning in Zone 2 (with `<|mask|>` visual grounding), while Zone 1 deterministic checks remain strictly bounded to verifiable text, geometry, sums, and dates—a check cannot read what the VLM missed.

## Beside Sarvam
Sarvam sells Indic document reading from its cloud at about ₹0.50 a page. aKriti differs in three ways: it runs on the user's own machine, it shows its evidence for every line, and its verdict can be re-checked on any computer. On raw reading accuracy a large cloud model will lead at first.

## Stages

| Stage | You end with |
|---|---|
| Your own small model (weeks 14–22) | the integer checker; how small it can be and still catch errors |
| aKriti (22–34) | a viewer, a 60-page court test set, the friends, the stated error rate |
| LibreOffice | built into LibreOffice itself, in its own C++ style: a scan opens as a document whose paragraphs keep their place on the page |
| Later | the small tier in Collabora Office, and in FilterTube to read thumbnails and help blur or hide them |

## The one open question
How small can the checker be and still catch errors? Nobody has published that. It is the first experiment, and the answer decides the design.

## Feasible?
Yes, if that experiment goes well. If simple ink checks do most of the work, the design gets much smaller.

## Status
Nothing built yet. One toy measurement done on four fonts. The shared core has started in `lipi`.
