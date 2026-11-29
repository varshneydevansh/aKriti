# Start here

**Date:** 2026-11-17. **Status:** active. One page. Everything else is detail behind it.

## The motto

> **Account for every bit.**

Every binary, every byte and every detail has a reason we can state. The same care applies to a case: Vinti prepares it and never judges it.

## The one idea

> A big, untrusted machine does the heavy work. A small integer check, the same on every computer, makes the result trustworthy, and says plainly what it cannot see.

The three projects apply that idea to sound, to paper and to procedure.

## The three projects

| | **Shruti** | **aKriti** | **Vinti** |
|---|---|---|---|
| **What it is** | Multi-tier speech model family (STT, TTS, and native full-duplex Speech-to-Speech) for Hindi, English, Hinglish, and Indic languages—from low-compute edge devices to large compute. Its product is **Bolio**. | Multi-tier Vision-Language Model (VLM) with **Kriti** (thinking/reasoning LLM) and 7 specialized visual experts for documents, stamps, OCR, and LibreOffice—from low-compute edge to server tiers. | A Corda-like decentralized court network (courts as notaries) and pre-processor. Uses Shruti and aKriti to segregate cases by complexity and surface adjournment drag. Never judges. |
| **How it works** | Pluggable open-weight bootstrapping + 7.5 Hz continuous-latent / 1-step MeanFlow duplex (Haru-4B recipe), per-word script renderer, two-code number read-back, and zero-shot voice cloning. | Pluggable open-weight VLM + Kriti adaptive thinking budget, dynamic foveated visual routing, 3-tier non-destructive restoration/super-resolution, and deterministic per-akshara verification. | Read-only eCourts/CNR sync + need-to-know court notary logs + deterministic complexity segregation (5–10 min fast-track vs. complex tracks) + malleable government APIs. |
| **What is new** | Native Indic full-duplex at 24 kHz, per-word Hinglish script choice, correction-cost objective, and two-code Hindi number read-back (29 vs 39). | Unified VLM + Kriti reasoning with 7-Friend visual evidence lenses, crop-level super-resolution with hallucination guards, and bit-exact receipts. | Courts as peer/supervising notaries, factual "dates after dates" drag signals, offline-verifiable citizen receipts, and NBF/eCourts API interoperability. |
| **Main user** | Hinglish & Indic speakers, DOKEY users, LibreOffice, courts | Document workers, DOKEY, LibreOffice/Collabora, registries, courts | Courts, court staff, citizens, and government portals (via APIs) |
| **First deliverable** | Shruti voice onboarding in DOKEY + Mac/edge Bolio dictation & duplex demo | aKriti Workbench (dual Table/Review-Card UI) + LibreOffice proof-of-concept | DOKEY centralized agreement pilot first; Vinti court-staff/judge APIs & cockpit next |

## What is decided

| Decision | In short |
|---|---|
| Accuracy before size | Each model comes in two tiers from one runtime: an accurate tier for Vinti and courts, and a small tier for LibreOffice, Collabora Office, FilterTube and phones |
| Our own implementation, in Rust | Everything we ship is ours. The agreed exceptions are listed in the [decisions index](decisions/README.md) |
| Vinti is for courts first | Companies get the same engine as a separate product on their own machines |
| Vinti stays separate from DRISTI | Ideas only, no code and no dependency |
| Speech inside courts | It is a feature of Vinti, not shown under the name Shruti |

## Order

Changed 2026-11-22: DoKey comes before Vinti.

1. **Shared core** (`lipi`): exact bytes, hashes, receipts and signatures.
2. **DoKey:** a flatmate app where every agreement is on a signed record. It is Vinti in miniature. See [projects/dokey.md](projects/dokey.md).
3. **Shruti, alongside DoKey:** first the training lessons and a small model. Its first real use is speaking your DoKey profile. Then the full hearing model, Bolio and the voice.
4. **aKriti:** the checker, the seven friends, the workbench. Its first real use is reading a rent agreement in DoKey.
5. **Vinti is parked** until Shruti and aKriti exist. It will reuse DoKey's record. Its court measurements can start any time.

## How they join

- Shruti and aKriti are each a **library**, a **local service** and an **app**. Anything can call them: LibreOffice, a phone app, or Vinti.
- Both produce a **receipt**: what was read or heard, the checker's verdict, and a hash.
- **aKriti's viewer is built once** and reused in Vinti. Only the right-hand panel changes.
- Vinti uses aKriti to check the fields a person types, and uses speech for dictation and read-back.
- Each lives in its own repository. Shruti and aKriti are public, Vinti is private, and a small public core is shared.

## Honest status

- Nothing of ours is measured in the field. Four small tests ran on synthetic inputs.
- Three Vinti designs were run as models. The court model overstated its gains, and the design was corrected.
- No user of any product has been asked yet.
- The plan is larger than one person's time. Stage 1 of the shared core is in progress.

## Where to read next

| If you want | Read |
|---|---|
| One page on each project | [projects/shruti.md](projects/shruti.md), [projects/akriti.md](projects/akriti.md), [projects/vinti.md](projects/vinti.md) |
| Vinti's full design | [projects/vinti-architecture.md](projects/vinti-architecture.md) |
| What Devansh has decided, with dates | [decisions/README.md](decisions/README.md) |
| Every stage and commit, with what is done | [roadmap.md](roadmap.md) |
| How the products are layered and how the APIs work | [build-plan.md](build-plan.md) |
| The rules for writing code | [constitution-draft.md](constitution-draft.md) |
| The full reasoning, corrections and killed ideas | [master-spec-2026-11.md](master-spec-2026-11.md) |
| The characters and their jobs | [brand-and-friends.md](brand-and-friends.md) |
| Every data set and idea we use, with its source | [credits.md](credits.md) |
