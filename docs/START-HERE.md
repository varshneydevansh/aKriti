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
| **What it is** | The speech engine for Hindi, English and Hinglish: dictation first, then reading aloud, then conversation. Its product is called Bolio. | Reads Indian documents and shows its evidence for every line. | A pre-processor for courts. It prepares cases the way a compiler prepares a program. It never judges. |
| **How it works** | Our own model hears. Our layer decides how each word is written, your way, and makes fixing cheap. | Any model drafts the text. A small checker compares each akshara with the ink and accepts, or sends it to a person. | It fetches a case, reads the papers once into a case sheet, works out the work left and what the case waits for, and proposes lists. The court decides. |
| **What is new** | Script chosen per word. It aims to reduce your effort to correct. Hindi numbers are read back so 29 and 39 cannot be confused. | The checker gives the same verdict on every computer, with a stated error rate. | Where known parts are placed: the supervising court replays and countersigns; a receipt verifies with no network. |
| **Main user** | You first, then anyone who dictates in Hinglish | LibreOffice users, registries, banks | Courts and government. Companies get a separate product |
| **First deliverable** | A Mac dictation app that types into any window | A viewer that shows each line, its evidence and its verdict | Three measurements in real courts, then the engine on one laptop |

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
