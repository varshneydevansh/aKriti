# Start here

**Date:** 2026-12-07. **Status:** active. One page. Everything else is detail behind it.

## The motto

> **Account for every bit.**

Every binary, every byte and every detail has a reason we can state. The same care applies to a case: Vinti prepares it and never judges it.

## The one idea

> A big, untrusted machine does the heavy work. A small integer check, the same on every computer, makes the result trustworthy, and says plainly what it cannot see.

The projects apply that idea to sound, to paper, to flatmate agreements, and to court procedure.

## The projects

| | **Shruti** | **aKriti** | **Vinti** |
|---|---|---|---|
| **What it is** | Multi-tier speech model family (STT, TTS, and native full-duplex Speech-to-Speech) for Hindi, English, Hinglish, and Indic languages—from low-compute edge devices to large compute. Its product is **Bolio**. | Multi-tier Vision-Language Model (VLM) with **Kriti** (thinking/reasoning LLM) and 7 specialized visual experts for documents, stamps, OCR, and LibreOffice—from low-compute edge to server tiers. | A Corda-like decentralized court network (courts as notaries) and pre-processor. Uses Shruti and aKriti to segregate cases by complexity and surface adjournment drag. Never judges. |
| **How it works** | Pluggable open-weight bootstrapping + 7.5 Hz continuous-latent / 1-step MeanFlow duplex, System-One single-token turn decisions, per-word script renderer, two-code number read-back, and zero-shot voice cloning. | Pluggable open-weight VLM + Kriti adaptive thinking budget, pixel-level mask grounding, dynamic foveated crops, 2-tier non-destructive restoration, and deterministic verification. | Read-only eCourts/CNR sync + need-to-know court notary logs + deterministic complexity segregation (5–10 min fast-track vs. complex tracks) + malleable government APIs. |
| **What is new** | Native Indic full-duplex at 24 kHz, 15-min personal/steno LoRA, per-word Hinglish script choice, correction-cost objective, and two-code Hindi number read-back (29 vs 39). | Unified VLM + Kriti reasoning with pixel-grounded visual latents, Beer–Lambert stamp separation, and cryptographically attested receipts. | Courts as peer/supervising notaries, factual "dates after dates" drag signals, offline-verifiable citizen receipts, and NBF/eCourts API interoperability. |
| **Main user** | Hinglish & Indic speakers, DOKEY users, LibreOffice, courts | Document workers, DOKEY, LibreOffice/Collabora, registries, courts | Courts, court staff, citizens, and government portals (via APIs) |
| **Visibility** | Open source (Apache-2.0) | Open source (Apache-2.0) | Private / proprietary |

## What is decided

| Decision | In short |
|---|---|
| Accuracy before size | Each model ships across **3 compute tiers** (`Edge / Small`, `Balanced / Desktop`, `Accurate / Server`) from one shared Rust core (`lipi`) |
| Pragmatic open weights, Rust core | Our own core engines and verification in Rust (`lipi/CONSTITUTION.md` Art. 20); permissive open model weights (Apache-2.0, MIT, OpenMDW-1.1) permitted behind pluggable contracts for both aKriti and Shruti |
| Open vs. Private repos | `lipi`, `aKriti`, and `Shruti` are open source (Apache-2.0); `DOKEY` and `Vinti` are private/proprietary |
| Vinti stays separate from DRISTI | Ideas only, no code and no dependency |
| Speech inside courts | It is a feature of Vinti, not shown under the name Shruti; zero emotion reading in courts |

## Order

Changed 2026-12-03: Build **`aKriti` first** (alongside `lipi-core`) so Devansh learns VLM/LLM engineering deeply on real documents before building `Shruti` (voice). **DOKEY** and cross-device **Bolio** dictation are parked for now; **Vinti** remains parked until both engines exist.

1. **Shared core (`lipi`):** exact bytes, 22-script aksharas, hashes, receipts, and Ed25519 signatures.
2. **aKriti (VLM + Kriti, active focus):** committed primary backbone **`Qwen4-35B-A3B`** (Apache-2.0, ~3B active MoE + 20.5B CPU-mmapped n-gram table, 1M context, local via ISTA-DASLab GSQ-RCO GGUFs or Magnitude NVMe streaming) + checker-steered foveated crops + Zone 1 `lipi-core` integer checker (`Pramana` / `score_bp`) & deterministic Tier 1–2 restoration + browser Workbench UI.
3. **Shruti (Bolio):** streaming Indic/Hinglish dictation + 15-min personal LoRA (Lane 2A) first, then 7.5 Hz full-duplex (Lane 2B) once `aKriti` is running.
4. **DOKEY & Vinti (parked):** DOKEY (flatmate agreements) and Vinti (court notary network) resume on top of `lipi` + `aKriti` + `Shruti`.

## How they join

- Shruti and aKriti are each a **library**, a **local service** and an **app**. Anything can call them: LibreOffice, a phone app, DOKEY, or Vinti.
- Both produce a **`lipi` receipt**: attested input/weight/adapter hashes, raw ML output, deterministic checker verdict, and SHA-256/Ed25519 signature.
- **aKriti's viewer is built once** and reused in Vinti. Only the right-hand panel changes.
- Each lives in its own repository: `lipi`, `aKriti`, and `Shruti` are public (Apache-2.0); `DOKEY` and `Vinti` are private.

## Honest status

- Nothing of ours is measured in the field. Four small tests ran on synthetic inputs.
- Three Vinti designs were run as models. The court model overstated its gains, and the design was corrected.
- No user of any product has been asked yet.
- Architecture docs were cross-validated and locked on 2026-12-07 (`aKriti`-first focus, `Qwen4-35B-A3B` primary backbone, open weights only with minimal dependencies, `lipi` aligned to Apache-2.0).

## Where to read next

| If you want | Read |
|---|---|
| One page on each project | [projects/akriti.md](projects/akriti.md), [projects/vinti.md](projects/vinti.md), [projects/dokey.md](projects/dokey.md), [projects/shruti.md](projects/shruti.md) |
| Vinti's full design | [projects/vinti-architecture.md](projects/vinti-architecture.md) |
| What Devansh has decided, with dates | [decisions/README.md](decisions/README.md) |
| Active documentation index | [README.md](README.md) |
| The rules for writing code | `lipi/CONSTITUTION.md` (canonical) and `lipi/STATE.md` |
| The full reasoning, corrections and killed ideas | [master-spec-2026-11.md](master-spec-2026-11.md) |
| The characters and their jobs | [brand-and-friends.md](brand-and-friends.md) |
| Every data set and idea we use, with its source | [credits.md](credits.md) |
