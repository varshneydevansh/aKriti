# aKriti

**One page. Updated 2026-12-06. Open Source (Apache-2.0).** Detail: [master spec](../master-spec-2026-11.md) §5, [restoration contract](../../specs/restoration-contract.md), [Kriti reasoning module](../akriti-kriti-reasoning-action-module.md). Characters: [brand and friends](../brand-and-friends.md).

## Core Delta-X (The One Idea)
**Any borrowed model may propose in Zone 2, but only our small, owned, bit-exact Rust checker (`lipi-core`, Zone 1) working at the akshara level accepts and signs an Indic text, number, date, ID, or geometry claim—and explicitly marks everything else `Ask` or `Unread`.** Tiers change the drafter, never the checker.

## What it is
aKriti is an **open-source (Apache-2.0), dependency-minimal Vision-Language Model (VLM)** with **Kriti** (a thinking/reasoning layer) and **7 logical visual-evidence stages**—built to read, ground, restore, and reason over complex documents, stamps, tables, charts, and everyday visual scenes from local desktop hardware up to servers.

## Who it is for
Document workers, LibreOffice/Collabora users, visually impaired users needing verified scene/text/label read-aloud (`aKriti` + `Shruti`), and downstream document/agreement applications.

## Locked 2026-12-06 Architecture Direction (Open Weights Only · Minimal Dependencies)

- **Committed Primary Backbone — `Qwen4-35B-A3B` (Apache-2.0):** ~35B total / ~3B active MoE + 20.5B memory-mapped n-gram table (0 VRAM), 3× Gated DeltaNet + 1× Qwen Sparse Attention, **1M native context**, native vision, and MTP drafter. Runs locally on a 24–32 GB Mac / single GPU via **ISTA-DASLab GSQ-RCO GGUFs** (`IQ2_S` 13.4 GB / `IQ3_XXS` 15.5 GB + `mmproj` 903 MB) or **Magnitude** NVMe-expert streaming (with a measured expert-residency plan hashed in `ModelManifest`). No unnecessary dependencies on third-party AI projects or closed APIs; `Shruti` supplies the speech front end.
- **Checker-Steered Vision Budget (Foveated + Optical Memory):** Compressed vision tokens (64–100 tokens/page) handle 300-page navigation and low-latency camera scene overview, **never** primary certification. Whenever the `lipi-core` integer checker's margin is low, only that region is re-encoded at higher resolution up to a full-resolution crop (caching frozen ViT embeddings across multi-turn PDF chat).
- **Owned System-One `<decide>` Jev Head (Apache-2.0, MIT / Apache-2.0 Recipes):** Adopt the `Qwen-Audio-Jev` single-pass `<decide>` head pattern (`Choice` $d\to 64$, `Noul` $d\to 1$, `Score` $d\to 10$ — zero autoregressive prose, quantised directly to `BasisPoints(i32)` advisory `Claim`s for `lipi-core`) on our own `Qwen4-35B-A3B` page crops (stamp/signature/candidate triage) and `Shruti` audio (enrolled-speaker voice-banking consent `Noul`, 160 ms = 7,680-sample @ 48 kHz streaming turn-taking, TTS quality pre-filter). Pair with NVIDIA `Nemotron-3.5-Decision-8B`'s Apache-2.0 NeMo AutoModel recipe invariants: escape control tokens inside untrusted `state` text (plus explicit `state_end` delimiter), shuffle options during training (`canonical_fraction: 0.5`) while evaluating in canonical order, keep embeddings/readout head frozen during LoRA, log NLL/Brier/ECE per slice, enforce group-disjoint splits + skip-never-truncate, and fingerprint the base checkpoint before merging adapters. Never ship `Qwen-Audio-3.1-Jev` `CC BY-NC-SA 4.0` weights.
- **Zone 2 Proposals → Zone 1 Integer Combinatorial Decoders:** One owned Rust combinatorial decoder family turns Zone 2 floating-point proposals (quantised to `BasisPoints(i32)`) into reproducible Zone 1 structure:
  1. **Reading order (`D²RO`-inspired, unhashed claim):** Zone 2 successor/relative scores → deterministic Rust Tarjan + Kahn topological sort with integer vote ties.
  2. **Pixel ↔ Akshara ↔ Audio alignment (`AksharaAlignment`):** Checker max-plus Viterbi backtrace over columns maps each verified akshara to its `PageRegion` and `SampleRange@48k` for synchronized pixel-to-audio highlighting.
  3. **Conservative Rectification:** Confident quarter-turns confirmed by integer *shirorekha* projection; small deskew via integer shear search; full homography (`conf ≥ 0.9` & `tilt ≥ 2°`) goes to drafter crops only, never to the Zone 1 checker.
- **2-Tier Non-Destructive Restoration & Image-Edit Invariant:** Original scans remain immutable evidence; generative/diffusion SR is **excluded** from evidence workflows. Tier 1 runs deterministic CPU optics (integer Beer–Lambert red-stamp ink separation, shear deskew, contrast); Tier 2 runs non-generative crop upscaling gated by verification. For user-requested image edits, pixels outside the edit mask must be **byte-identical** to the original, and text-replace edits are re-read against what the user typed.
- **Two-Zone Determinism Boundary (`lipi` Art. 9 & 22):** Neural proposals run in Zone 2 and cross into Zone 1 via `Proposal v1` bytes (pinning `model_id`, `weights_licence`, `data_licence`, `quant_profile`, `runtime_fingerprint`, `adapter_hash`, `input_hash`, `output_hash`). Scene descriptions, open chat, and visual edits are explicitly labelled `unchecked` and never marked verified.
- **Data & Eval Hygiene:** 60-page real-scan eval set locked with akshara n-gram + integer pHash decontamination, release-date split, blank-crop negatives (testing `no vacuously true` passes), and ≥99% render-match checks. Training uses Colab A100 credits (`SynthVision` rank-64 LoRA + `PocketRL` RLVR rewarded by `lipi` gates + Hindi script-purity check + `MiniMax-M4` Mill Mechanical Gate).

## Compute Tiers (Same `lipi-core` Checker Across Every Tier)

| Tier | Where it runs | Drafter & Architecture Focus |
|---|---|---|
| **Edge / Small** | LibreOffice, Collabora, FilterTube, phones, old court laptops | Compact Apache-2.0 VLM or our own small Devanagari line reader + Tier 1 deterministic CPU optics (Beer–Lambert ink separation, integer shear deskew) |
| **Balanced / Desktop (Primary)** | Local 24–32 GB Mac / single GPU (`M4`, `RTX`) | **`Qwen4-35B-A3B`** (ISTA-DASLab GSQ-RCO `IQ2_S`/`IQ3_XXS` GGUF or Magnitude NVMe streaming; 20.5B n-gram table mmapped on CPU, 0 VRAM) + checker-steered foveated crops + Tier 2 non-generative crop upscaling + `Shruti` speech front end |
| **Accurate / Server** | Multi-page dossiers & heavy batch nodes | Full-precision / higher-bit `Qwen4-35B-A3B` + independent multi-reader verification & Stage 2 `PocketRL` RLVR LoRA adapters |

## What it cannot read
- **Handwriting, Urdu, Kaithi, and Modi script.** As designed, aKriti certifies printed Devanagari and Latin. Anything else is marked `Unread` ("found, not read") and handed to a person.
- **Stamps, seals, signatures, and thumbprints** are one class: ink that is not text, present here. aKriti does not claim whose they are.
- **Authenticity of a document:** three strengths only — an offline cryptographic signature check; an issuer-system lookup marked `seen`; or ink alone, which proves nothing about the source.

## What it does not promise
A dishonest drafter that tries many look-alike swaps can get one through. Invented and dropped text is caught; honest errors are bounded. Scene descriptions, open chat, and visual edits are explicitly labelled `unchecked`.

## What we write ourselves
The deterministic `lipi-core` verifier (including Unicode 18.0 normalization, integer combinatorial decoders, and Ed25519 receipts), the 7 logical visual-evidence stages, the scorecard, the `aKritiDoc` bundle format, the Rust service, the browser workbench, and the LibreOffice C++ integration. All external ideas and bars-to-beat (including `PaddleOCR-VL-1.8`, `DeepSeek-OCR 2`, `Mirage`, `LiteParse`, `Patram 1.5`, `LekhyaAI`) are tracked in [docs/credits.md](../credits.md) rather than duplicated here.

## R&D Backlog (Deferred — Post-v1)
Explicitly parked until Stage 1 (`lipi-core` + `aKritiDoc` + local `Qwen4-35B-A3B` verified pipeline) ships and passes the real-scan 60-page eval set:
- **Akshara-keyed CPU-`mmap` n-gram memory** (Voltron-1.2 mechanism keyed on `lipi` akshara IDs rather than BPE pairs for future own small Indic Edge models).
- **Derived SVG redraws** (Unlimited-SVG idea: any generated SVG is a derived artifact, never evidence; all numbers must trace to accepted `lipi-core` claims).
- **Cartesia H-Net** byte-level dynamic chunking, **e-means** glyph clustering, **CRAM** Zone 2 constraint proposer, **MFlashKV** 4 KiB KV blocks, and **BITCOS**.

## Beside Cloud OCR
Cloud Indic OCR services run remotely per page and return unverified strings. aKriti runs on the user's own machine, binds every accepted value to its exact pixel region, and produces a receipt that any other computer can replay bit-for-bit.

## Stages

| Stage | You end with |
|---|---|
| `lipi-core` + integer checker | Deterministic Rust verifier, akshara splitter, combinatorial decoders, and measured minimum checker size |
| `aKriti` v1 (`Qwen4-35B-A3B` + Workbench) | Browser viewer, decontaminated 60-page real-scan test set, verified receipts, and synchronized akshara highlighting with `Shruti` |
| LibreOffice & later | Native LibreOffice C++ scan-to-document integration, Collabora Office, and FilterTube thumbnail checking |

## The one open question
How small can the Zone 1 integer checker be and still catch errors on real Indian scans? That experiment decides the final checker budget.

## Status
`lipi-core` has started in `lipi` (Unicode 18.0 NFD/NFC normalization, core types, and `lipi-bin` CLI); one toy ink-count test is done on four fonts; `aKriti` pipeline implementation is next.
