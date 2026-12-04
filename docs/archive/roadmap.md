# Roadmap: every stage and commit, per project

**Updated:** 2026-11-22. **Status:** active. This is the map of all the work. The reasons are in the [master spec](master-spec-2026-11.md); the rules are in the constitution.

## How to read it

| Mark | Meaning |
|---|---|
| ✓ `abc1234` | done; the commit exists |
| ▶ | next |
| · | planned |
| **NEW** | something we did not find done elsewhere |
| (exp) | an experiment: its card, with a kill threshold, is committed before the run |

- Each row is one commit unless it says otherwise.
- IDs start with the repository: **L** = `lipi`, **S** = `shruti`, **A** = `akriti`, **D** = `dokey`, **V** = `vinti`.
- Rows near the top are exact. Rows further away are firm in order and purpose, and their wording is settled when the stage starts, because the measurements before them can change them.

## Summary

| Project | Stages | Rows on this map | Done | Marked NEW | Next |
|---|---|---|---|---|---|
| `lipi` (shared core) | L0–L6 | 52 | 15 | 4 | L2.1 |
| `shruti` | S0–S7 | 83 | 0 | 14 | S0.1, then S6.1, alongside DoKey |
| `akriti` | A0–A7 | 74 | 0 | 10 | A0.1, after S6 |
| `dokey` | D0–D8 | 75 | 0 | 2 | D0.1, after L2 and L3.3 |
| `vinti` | V0–V9 | 69 | 3 models run; no product code | 4 | parked; V0.1 any time |

353 rows in all, counted 2026-11-26. 15 are done.

**Motto: account for every bit.** Accuracy comes before size (Devansh, 2026-11-16). Each model has an accurate tier for Vinti and courts and a small tier for LibreOffice, Collabora Office, FilterTube and phones, both from one runtime.

## Order across projects

Changed 2026-11-22 by Devansh's decisions: DoKey is built first, Shruti and aKriti join it as they become ready, and Vinti is parked until they exist. The weeks in the earlier table were not being met, so this table gives order only.

**Two lanes.** The build lane ships a product. The model lane is where training is learned. The rule of thumb is four rows of the build lane, then one rung of the model lane.

| Lane | Order | Work | Why here |
|---|---|---|---|
| Build | 1 | L2.1–L2.11: exact bytes, hashes, proofs, receipts, signatures, the structure check and the practice row. Then L3.3, the calendar | DoKey's record stands on these; its notice dates need the calendar |
| Build | 2 | D0–D7: DoKey, to a pilot in one area | A real product, with a place kept for speech and for reading papers |
| Model | alongside | S6.1–S6.6: a network, its training, and Shruti Zero on about 100 hours | The skill an AI lab asks for. Training runs wait for hours, so it fits beside the build lane |
| Model | then | L3.4, L3.6, L4.1, L5, then S3.1–S3.5, S3.9, S3.11 and S3.12, then S6.9–S6.11: Shruti Zero in our own Rust program, limited to what a profile question can be answered with, in the browser | A narrow job is where a small model can be accurate. The browser build is L4.1; number words are L3.4 and L3.6 |
| Build | 3 | D8.1: speak your DoKey profile | Shruti's first real use |
| Model | then | L1.6–L1.12, the rest of L3, L6, S1–S5: the full hearing model, Bolio, the voice | |
| Model | then | A1–A6: aKriti | It reuses Shruti's model shape and check |
| Build | 4 | D8.2: read a rent agreement into the deal | aKriti's first real use |
| Parked | | V2–V9: Vinti. It will reuse `bahi` from DoKey | It needs aKriti, and Shruti for dictation |
| Any time, no code | | V0: the court measurements | They decide what Vinti builds |

## Handing one row to any coding agent

Any agent can do one row: Claude, Gemini, Antigravity or Codex. Paste this, with the row filled in.

```text
You are working in the <repository> repository.
Read AGENTS.md, STATE.md and CONSTITUTION.md first.

Do exactly one row of the roadmap: <ID> "<commit title>".
- Touch only: <the "Where" column>.
- Before writing, say in three lines what this row does and what it does not.
- One concept, about 150 hand-written lines, with its tests in the same commit.
- Prefer deleting to adding. No wrapper that has one caller.
- No new dependency. Whole numbers only on any path to a hash.
- If the row uses an outside idea or data set, it must already be in the credits page; name it on an `Idea-from:` line in the commit message.
- Run `just check`. It must pass.
- If it fails twice for the same reason, stop and report. Do not try a third
  fix that rests on the same assumption.
- Never quiet a structure error by moving code around or by adding to the
  allow file. That file changes only on Devansh's word.
- Write the commit message from .gitmessage, with the Lesson line and
  "Assisted-by: <tool and model>; explain-back pending".
- Commit on the current branch. Do not merge and do not push.
- If a tool, a doc or a rule got in your way, add one line to
  docs/papercuts.md: tried, expected, happened, fix.
- Then stop. Do not start the next row.
- Finish with three questions I should be able to answer about this commit,
  and one input for me to work through by hand.
```

**Reviewing a row.** When a second agent reviews the commit, a finding counts only if it comes with a failing test or a command that shows it. Opinions without a run are dropped.

A row is done when its line in `docs/course/progress.md` says `passed`. That check is the explain-back, and it is where the learning happens.

---

# lipi: the shared core

Repository `~/lipi`. Public licence MPL-2.0. Everything here must give the same answer on every computer.

## L0. Workshop (done)

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| L0.0 | start the repository with a licence and a readme | `LICENSE`, `README.md` | file-level copyleft | ✓ `65ee964` |
| L0.1 | adopt the constitution | `CONSTITUTION.md`, `docs/decisions/` | decision records | ✓ `5bdcbe8` |
| L0.2 | workspace root and pinned toolchain | `Cargo.toml`, `rust-toolchain.toml` | same compiler everywhere | ✓ `cf90385` |
| L0.3 | workspace lints | `Cargo.toml`, `clippy.toml` | rules the compiler checks | ✓ `ad8258c` |
| L0.4 | justfile with check and check-fast | `justfile` | one entry point | ✓ `5922e18` |
| L0.5 | commit template and hook | `.gitmessage`, `.githooks/` | git hooks | ✓ `9066809` |
| L0.6 | CI on Linux x86 and ARM | `.github/workflows/` | test where users are | ✓ `6e9441c` (never run: no remote) |
| L0.7 | licence and advisory check | `deny.toml` | dependency policy | ✓ `4a2581e` (not run locally) |
| L0.8 | glossary with the unit list | `GLOSSARY.md` | units in names | ✓ `ce79cda` |
| L0.9 | state file, agent guide, changelog | `STATE.md`, `AGENTS.md` | one home per fact | ✓ `a84fe9e` |

## L1. Text

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| L1.1 | pin the Unicode 18.0 data files | `data/unicode/18.0.0/` | vendoring data | ✓ `a48a1f1` |
| L1.2 | generate the normalisation tables | `crates/xtask/`, `tables.rs` | generated code | ✓ `fae2eab` |
| L1.3 | decompose text (NFD) | `normalize.rs` | canonical equivalence | ✓ `cf21cde` |
| L1.4 | compose to normal form (NFC) | `normalize.rs` | blocking; क़ normalises to two | ✓ `1899ded` |
| L1.5 | record normalisation in state and changelog | `STATE.md` | | ✓ `3492a55` |
| L1.6 | pin Unicode's script and Indic category files | `data/unicode/18.0.0/` | where letter classes come from | · |
| L1.7 | generate the class table for Devanagari and the eight other main Indian scripts from the same files | `xtask`, `class_table.rs` | why generate, not type; one grammar, many scripts | · |
| L1.8 | akshara grammar as a state machine | `akshara.rs` | finite-state machines | · |
| L1.9 | flag marks with no letter to sit on | `akshara.rs` | a cheap error signal | · |
| L1.10 | check against Unicode's published cluster tests | `tests/` | differential testing | · |
| L1.11 | benchmark akshara splitting | `benches/` | measure first | · |
| L1.12 | split without allocating | `akshara.rs` | where time goes | · |

## L2. Records and proofs

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| L2.1 | one exact byte form for a typed record | `canonical.rs` | six ways bytes can differ | ▶ |
| L2.2 | refuse decimals, non-normal text and duplicate keys | `canonical.rs` | loud error beats silent fix | · |
| L2.3 | add an audited SHA-256 | `Cargo.toml`, decision record | why we never write cryptography | · |
| L2.4 | hash tree root and inclusion proof | `merkle.rs` | leaf and node prefixes | · |
| L2.5 | consistency proof | `merkle.rs` | what a witness learns | · |
| L2.6 | salted commitment | `commit.rs` | guessing a hashed case number | · |
| L2.7 | receipt, version 1 | `receipt.rs`, `schemas/` | the seam to Vinti | · |
| L2.8 | known-answer vectors shared across languages | `testdata/vectors/` | agreeing without sharing code | · |
| L2.9 | add an audited Ed25519 signature check | `Cargo.toml`, decision record | a signature proves who, a hash proves what | · |
| L2.10 | a structure check on every build (deslop-please): no module cycles, no tangles, no field known outside its module, no shallow module, no over-long file or over-wide folder. A report at first; it fails the build from D0 on. Needs `rust-analyzer` added to the pinned toolchain, as its own commit. The allow file starts with one entry, the generated `tables.rs`, with its reason. First run, 2026-11-24: that file was the only finding | `justfile`, `AGENTS.md`, `rust-toolchain.toml` | deep modules, narrow interfaces | · |
| L2.11 | a practice row with three checks: `just check` passes, only the named files changed, no protected file touched. A new agent or model does it three times before it gets a real row; `progress.md` records which agent did each row and whether it passed first time | `xtask`, `docs/course/practice.md` | test the worker before trusting the work | · |

## L3. Numbers and checks

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| L3.1 | mod-97 check | `checks.rs` | check digits | · |
| L3.2 | PAN and GSTIN check characters | `checks.rs` | checks already in Indian life | · |
| L3.3 | our own calendar: weekday from a date | `calendar.rs` | integer date arithmetic | · |
| L3.4 | Hindi number words 0–99 and their look-alike pairs | `packs/hi/numbers` | why 29 and 39 collide | · **NEW** |
| L3.5 | two-code read-back check | `checks.rs` | redundancy as error detection | · **NEW** |
| L3.6 | number words past 99 and the spoken fractions: sau, hazaar, lakh; saadhe, sava, paune, dedh, dhai. Needed by S6.10 for a time or an amount | `packs/hi/numbers` | "saadhe gyarah" is 11:30, not two numbers | · |

## L4. Interfaces and guarantees

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| L4.1 | C interface and WebAssembly build | `crates/lipi-ffi/` | the one place for `unsafe` | · |
| L4.2 | same hashes on Mac, Linux x86, Linux ARM | CI | the central promise, tested | · |
| L4.3 | line budget checked in CI | `xtask` | small on purpose | · |

## L5. Small state-machine engine (needed by S2)

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| L5.1 | a state machine with integer weights | `crates/lipi-fst/` | weights on arcs | · |
| L5.2 | compose two machines | `compose.rs` | chaining rules | · |
| L5.3 | cheapest path | `path.rs` | minimum-and-add is exact | · |
| L5.4 | the n cheapest paths | `path.rs` | alternatives | · |
| L5.5 | invert a machine | `invert.rs` | reading rules backwards | · |

## L6. Alignment and the check (needed by S6 and A2)

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| L6.1 | integer alignment score | `crates/lipi-align/` | checking is cheaper than reading | · |
| L6.2 | score every single swap in one pass | `swap_scan.rs` | forward and backward sweeps | · **NEW** |
| L6.3 | wrap-around integers give one result; 7-bit bound | `tests/` | why x86 differed | · **NEW** |
| L6.4 | random self-check of a matrix product | `selfcheck.rs` | Freivalds, 1977 | · |
| L6.5 | a certificate you can check as you go | `certificate.rs` | Wald's sequential test | · |

---

# Shruti

Repository `~/Shruti`. Depends on `lipi`. **Order changed 2026-11-22:** S0 and S6.1–S6.6 start now, beside DoKey, and need nothing from `lipi`. S6.9–S6.11 need L3.4, L3.6, L4.1, L5 and the S3 rows named in the order table. The rest follows.

**Changed 2026-11-11:** Shruti uses no borrowed model weights (lipi decision 0004). So S6 (your own model) now comes before S3 and S4, S3 runs our own model and not an open one, and the order of S3 to S6 is being settled by decision 0014. Other models appear only in S1, as the bar to beat.

## S0. Workshop

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| S0.1 | the files every agent reads first: `AGENTS.md`, `STATE.md`, a copy of the constitution, the commit message template | repo root | one rulebook, many repositories | · |
| S0.2 | Rust workspace, pinned toolchain, lints, justfile, commit hook; the local `lipi` by path | repo root | the same checks everywhere | · |
| S0.3 | the training corner: Python with a lock file, kept apart from anything that ships | `python/` | tools that train are not tools that ship | · |

## S1. Hearing: measure before building

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| S1.1 | manifest for 30 minutes of my own dictation | `data/manifests/` | sample rate, bit depth | · |
| S1.2 | word error rate with alignment | `python/shruti_eval/` | edit distance | · |
| S1.3 | script-neutral error rate | `python/shruti_eval/` | "kya" is not a hearing error | · |
| S1.4 | card: the open base on Hindi, Hinglish, my audio (exp) | `experiments/EXP-0001/` | fixing the kill rule first | · |
| S1.5 | result for EXP-0001 | `experiments/EXP-0001/` | how much error was only script | · **NEW** (unpublished numbers) |
| S1.6 | is the right word among the alternatives? (exp) | `EXP-0002/` | what later features depend on | · |
| S1.7 | share of Hindi errors that are vowel length (exp) | `EXP-0003/` | | · |
| S1.8 | Hindi against English at 4-bit (exp) | `EXP-0004/` | what shrinking loses | · |
| S1.9 | what we measured | `docs/reference/measurements.md` | | · |
| S1.10 | two bars on the public Hindi sets: Udgam's 29.5 MB model and Adalat AI's Koyal, on our own harness, with 100 silent clips (exp) | `experiments/` | a like-for-like bar | · |
| S1.11 | the per-language table kept in the repository: usable hours (counted 2026-11-11: about 20,200 across 22 languages), an outside test set, and a named reader for each | `docs/reference/languages.md` | data and a checker decide the order, not preference | · |
| S1.12 | a checking page: a reader hears 100 clips and taps the wrong words; the result is a signed file | `apps/check/` | making a volunteer's half hour count | · |

## S2. Writing it your way

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| S2.1 | schwa rules, tested on a word list (exp) | `packs/hi/schwa` | why कमल is "kamal" | · |
| S2.2 | Devanagari to Roman as a weighted machine | `packs/hi/translit` | rules as data | · |
| S2.3 | Roman to Devanagari by inverting it | `shruti-engine/render` | inversion is free | · |
| S2.4 | round trip through the vocabulary | `tests/` | where it fails and why | · |
| S2.5 | script choice per word with a switching cost | `render/choose.rs` | cheapest path by hand | · **NEW** |
| S2.6 | learn from one correction (exp) | `render/profile.rs` | one fix changes many words | · **NEW** |
| S2.7 | numbers: lakh, crore, dates, sections | `render/numbers.rs` | forbidden changes | · |
| S2.8 | re-render words after the fact | `render/rerender.rs` | keeping what was said apart from how it is written | · **NEW** |

## S3. Our own program to run the speech model

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| S3.1 | read a weights file | `shruti-engine/model/weights.rs` | what a model file holds | · |
| S3.2 | a tensor and matrix multiply, with a benchmark | `model/tensor.rs` | where the time goes | · |
| S3.3 | audio to features in fixed point | `model/features.rs` | one 10 ms frame | · |
| S3.4 | convolution that shortens the sequence | `model/subsample.rs` | fewer frames, less work | · |
| S3.5 | attention block | `model/attention.rs` | what attention computes | · |
| S3.6 | cache between chunks | `model/stream.rs` | streaming without recomputing | · |
| S3.7 | prediction network and joint | `model/transducer.rs` | the blank symbol | · |
| S3.8 | greedy decode | `model/decode.rs` | reading output step by step | · |
| S3.9 | the first two of three checks, on 100 clips: the training model against a whole-number reference, within a stated tolerance; that reference against our Rust, exactly. The third is S3.12 | `tests/` | proving a rewrite is faithful | · |
| S3.10 | 8-bit and 4-bit weights, measured (exp) | `model/quant.rs` | size against accuracy | · |
| S3.11 | rounding, saturation and overflow written into the model format; rescale by shifts only | `model/quant.rs` | why "8-bit" alone is not the same bits everywhere | · |
| S3.12 | the plain path and the fast path give the same bits, as a self-test that ships | `model/selftest.rs` | a check the user's machine runs | · **NEW** (unpublished for speech) |
| S3.13 | turn the numbers before rounding them: flip signs, then a Hadamard turn (additions only), so large values are spread evenly and one scale with few bits may be enough. Measured on weights and on the cache between chunks, against one scale per block (exp) | `model/quant.rs` | why rounding hurts most where a few numbers are huge | · |

## S4. Engine, service and app

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| S4.1 | three text states | `shruti-engine/text_state.rs` | committed text never changes | · |
| S4.2 | measure correction cost | `shruti-engine/cost.rs` | a better target than error rate | · **NEW** |
| S4.3 | visible gap for unsure words | `text_state.rs` | never guess a wrong word | · |
| S4.4 | choose the cheapest action per stretch | `decide.rs` | write, gap, ask, wait | · **NEW** |
| S4.5 | vocabulary in both scripts, scoped to a session | `vocab.rs` | one entry, many spellings | · **NEW** |
| S4.6 | decoy words (exp) | `EXP-`, `tests/` | does "Vinti" damage "twenty"? | · |
| S4.7 | type two letters to fix a word, across scripts | `repair.rs` | `va` finds वार्ष्णेय | · **NEW** |
| S4.8 | ask again for one word; spell mode "क से कमल" | `repair.rs` | repair as a radio link | · |
| S4.9 | random spot-checks of uncorrected words (exp) | `audit.rs` | honest confidence | · **NEW** |
| S4.10 | service: a recording in, text out | `shruti-serve/` | how an API works | · |
| S4.11 | service: live audio stream | `shruti-serve/` | streaming | · |
| S4.12 | service: render, vocabulary, receipts | `shruti-serve/` | versioned endpoints | · |
| S4.13 | Mac app: menu bar, hotkey, safe paste | `apps/shruti-mac/` | a thin shell | · |
| S4.14 | LibreOffice dictation | `libreoffice/` | calling the service | · |
| S4.15 | five people use it for a week | `docs/reference/` | what they corrected most | · |

## S5. Speaking

**Changed 2026-11-17:** the voice that ships is our own, trained on open recordings after our own hearing model exists, because the hearing model supplies the timing. An open voice appears only in S5.3, as an experiment. The accurate tier is built first; a small tier of about 5 million parameters follows for LibreOffice and phones. Detail: [projects/shruti.md](projects/shruti.md).

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| S5.1 | speak-then-recognise harness | `python/shruti_eval/` | round-trip error | · |
| S5.2 | text to sounds, reusing S2 | `shruti-engine/speak/frontend.rs` | one module, two directions | · **NEW** |
| S5.3 | Roman Hinglish in front of an open Hindi voice (exp) | `EXP-` | what the front end alone gains | · |
| S5.4 | numbers read back in two codes | `speak/readback.rs` | 29 and 39 cannot collide | · **NEW** |
| S5.5 | new word: speak it, hear it, repair it | `vocab.rs` | admission test | · **NEW** |
| S5.6 | service: text in, audio out | `shruti-serve/` | | · |
| S5.7 | read aloud in LibreOffice | `libreoffice/` | | · |
| S5.8 | speak in whole aksharas: each akshara's sound is written as one block, and all blocks at once, against writing one sound frame after another (exp) | `EXP-` | speed comes from writing whole units | · |

## S6. Your own model

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| S6.1 | a two-layer network with hand-written gradients | `python/learn/` | backpropagation on paper | · |
| S6.2 | the same in PyTorch; compare | `python/learn/` | what autograd records | · |
| S6.3 | the alignment sum on paper, then in code | `python/learn/ctc.py` | summing over alignments | · |
| S6.4 | the loss from scratch; compare with the library | `python/learn/ctc.py` | where the gradient flows | · |
| S6.5 | Shruti Zero: a small model on about 100 hours (exp) | `python/shruti_train/` | reading a loss curve | · |
| S6.6 | greedy decode, then beam search | `python/shruti_train/` | what the beam keeps | · |
| S6.7 | detection against checker size (exp) | `EXP-` | per unit against per line | · **NEW** (unpublished curve) |
| S6.8 | same score on Mac and x86 (exp) | `EXP-` | which instruction broke it | · |
| S6.9 | run Shruti Zero in our own program: S3.1–S3.5 done first, then its own decode (drop repeats, then drop blanks). Shruti Zero is trained with the S6.4 loss, so the prediction network of S3.7 is not used | `shruti-engine/model/ctc.rs` | the simplest decoder there is | · |
| S6.10 | limit decoding to what one profile question can be answered with (a time, an amount, yes or no, a short list). Uses L5, and L3.4 and L3.6 for number words | `shruti-engine/decode/` | a small model is accurate when the job is narrow | · |
| S6.11 | Shruti Zero in the browser (needs L4.1), with each heard field shown for the speaker to confirm | `shruti-engine/`, WebAssembly | DoKey's D8.1 | · |
| S6.12 | the same small model with a second language added: what Hindi loses and what the new one gains (exp) | `experiments/` | sharing sounds across languages | · |
| S6.13 | every training run records the rented hours it took to reach a fixed error; a trick counts only if it gets there sooner than the plain run | `python/shruti_train/` | how an idea earns its place | · |
| S6.14 | the same middle layers run three times, against a plain model of the same download size and one of the same running cost (exp) | `EXP-` | stored bytes against running time | · |
| S6.15 | train in the numbers we ship: whole-number forward pass from the first step, one scale per small block (exp) | `python/shruti_train/` | why a looped model breaks at 4 bits with one scale | · |
| S6.16 | sound features as whole-number bins, against the usual features at equal model size (exp) | `EXP-` | an input with no floating point | · |
| S6.17 | the quick decode first; search more widely only on the stretch the check rejected (exp) | `python/shruti_train/` | effort goes where the doubt is | · |
| S6.18 | train with sound that is not ours to write: silence, music, a language we do not cover. Count how often words come out anyway (exp) | `python/shruti_train/` | "nothing here" has to be taught | · |
| S6.19 | one body with two ways to write the answer, trained together: the quick one for the browser, the careful one for the accurate tier (exp) | `python/shruti_train/` | two tiers from one model | · |

## S7. Later

| ID | Work | Status |
|---|---|---|
| S7.1 | Windows and Android shells | · |
| S7.2 | a language pack: script table, word list, a test set, and a named person who reads that language and checked it. Order from S1.11 | · |
| S7.3 | conversation: hear, think, speak | · |
| S7.4 | the small voice tier (about 5 million parameters, no separate sound-wave model), measured against the accurate tier | · |
| S7.5 | speech inside Vinti: dictation and read-back as Vinti features | · |

---

# aKriti

Repository `~/aKriti`. Depends on `lipi`. Starts after S6, because it reuses that model and the alignment check.

**Added 2026-11-17:** the viewer (A6) is built once and reused in Vinti, where only the right-hand panel changes. What aKriti cannot read (handwriting, Urdu, Kaithi, Modi) is marked "found, not read". Stamps, seals, signatures and thumbprints are one class: ink that is not text, present here.

## A0. Workshop

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| A0.1 | the files every agent reads first: `AGENTS.md`, `STATE.md`, a copy of the constitution, the commit message template | repo root | one rulebook, many repositories | · |
| A0.2 | Rust workspace, pinned toolchain, lints, justfile, commit hook; the local `lipi` by path | repo root | the same checks everywhere | · |
| A0.3 | sort what the repository already holds (`core`, `workbench`, `verification`, `specs`): keep, move or retire, each with a line of why | repo root | old plans are evidence, not code | · |

## A1. Measure

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| A1.1 | Hindi token cost of four drafters on 50 court lines (exp) | `experiments/` | why a rule costs four tokens a word | · **NEW** (unpublished) |
| A1.2 | read-only viewer: page, boxes, hover to block | `apps/workbench/` | the labelling tool | · |
| A1.3 | the 60-page set with a tally of stamps, rotation, scripts | `data/manifests/` | first counts of their kind | · **NEW** |
| A1.4 | open readers compared by look-alike class (exp) | `experiments/` | where they fail together | · |
| A1.5 | share of pages that are born-digital (exp) | `experiments/` | how much the drafts save | · |
| A1.6 | bars on real scans: the 7.5 MB PaddleOCR Devanagari reader and IndicOCR; and LiteParse with OCRia-nano-1 (8.1 million weights), only if its licence allows measuring (exp) | `experiments/` | rendered text flatters a reader | · |
| A1.7 | the page record: regions with ids, values that point to a region, who produced each value and whether the check accepted it | `akriti-engine/record.rs` | every value carries its evidence | · |
| A1.8 | print and scan: pages whose text we already hold, printed, then scanned and photographed, in any script (exp) | `data/manifests/` | real scans with exact labels, made at home | · |
| A1.9 | score every reader three ways: characters right, whole lines right, and its worst page (exp) | `experiments/` | 98.8% of characters was 63.5% of whole lines in one published Hindi reader | · |
| A1.10 | trap pages, about 20 of each kind: a blank form, a ticked and an unticked box, a blurred amount, a form that disagrees with itself, a value that is not on the page, and a look-alike beside the right value (an Aadhaar number where a PAN is asked). Each page carries the wrong answer a careless reader gives and the reason we must give (exp) | `data/manifests/` | you cannot claim honesty you never tested | · |

## A2. The check

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| A2.1 | cut a page into lines (integer) | `akriti-engine/rekha/` | ink and gaps | · |
| A2.2 | the S6 model on line images | `python/akriti_train/` | what changed besides the input | · |
| A2.3 | Kriti: score a draft in one pass | `akriti-engine/kriti/` | L6 reused | · |
| A2.4 | Bindu: rivals and margins for ि and ी (exp) | `akriti-engine/bindu/` | why a dictionary cannot settle बाद/वाद | · **NEW** |
| A2.5 | ink counts as an ordered sequence per stem (exp) | `bindu/syndrome.rs` | why a plain count misses ि against ी | · **NEW** |
| A2.6 | the fork: pixel-only checks against the neural check (exp) | `experiments/` | what leaves the trusted code | · **NEW** |
| A2.7 | measure hit rate from boilerplate, with no labels (exp) | `kriti/probe.rs` | tag-and-probe | · **NEW** |
| A2.8 | each step of the line model maps to a column of the image: the ink for each akshara | `kriti/span.rs` | where a reading came from | · |
| A2.9 | keep the top few readings at each step, and "none of these" | `kriti/candidates.rs` | a checker needs rivals | · |
| A2.10 | the A2.2 line model as the small tier's own drafter, on real scans beside the two bars of A1.6 (exp) | `experiments/` | can a few million weights of ours stand between 85% and 96%? | · **NEW** (unpublished) |
| A2.11 | when the exact check rejects a line: run the shared middle again, or read it at twice the size, or send it to the accurate tier. Which recovers most per second, with no more wrong accepts (exp) | `experiments/` | think longer, look closer, or ask a bigger model | · **NEW** (combination not found published) |
| A2.12 | a line reader with no attention and no memory cells, only convolutions, against the S6 shape at equal size on Devanagari lines (exp) | `experiments/` | the easiest body to run in whole numbers; nobody has published this for Devanagari | · |
| A2.13 | train the line reader with crops that hold no text: stamps, signatures, blank paper. Count how often it reads something anyway (exp) | `experiments/` | "nothing here" has to be taught | · |
| A2.14 | a long line is read in overlapping windows; every column of an overlap belongs to exactly one window, so the pieces join exactly and nothing is read twice | `kriti/window.rs` | seeing the neighbour is not the same as owning it | · |
| A2.15 | give the reader features from two depths, an early one for small marks and a late one for shapes, and shrink along the line only so a matra is not averaged away. Measured on the ि/ी and nukta pairs (exp) | `experiments/` | small marks live in early layers | · |

## A3. The other friends

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| A3.1 | one shape for every friend's reading | `akriti-engine/reading.rs` | so one can be removed | · |
| A3.2 | Kagaz: rotation, skew, scripts present, with "none of ours" as an answer | `kagaz/` | integer page geometry | · |
| A3.3 | Kagaz: the text layer against the pixels, value by value and akshara by akshara: ink where the text says, none where it says nothing | `kagaz/` | hidden text; a second reading must be checked, not trusted | · |
| A3.4 | Mohar: ink that is not text | `mohar/` | stamps and signatures | · |
| A3.5 | Phoolu: dates, sections, case numbers | `phoolu/` | L3 and L5 reused | · |
| A3.6 | Phoolu: amounts add up; weekday matches date. A sum may support or refute a value read from a hard-to-read region | `phoolu/` | redundancy across a file | · |
| A3.7 | Uljhan: disagreement between sources | `uljhan/` | | · |
| A3.8 | unclaimed ink | `rekha/` | catching dropped text | · |
| A3.9 | remove one friend at a time (exp) | `experiments/` | which earn their place | · |
| A3.10 | font trust: a PDF can say what a glyph means in up to three places; where they disagree, that font's text is only a draft | `kagaz/font.rs` | a map can be valid and still wrong | · |
| A3.11 | an invisible text layer over a scan is another program's reading: a draft with an unknown producer, never a second witness | `kagaz/` | two copies of one guess are one guess | · |
| A3.12 | reading order by cutting the page at its emptiest bands, in whole numbers | `rekha/order.rs` | the XY-cut, by hand first | · |
| A3.13 | name the lines we already cut (heading, table cell, footer, caption) instead of asking a model to write the layout (exp) | `experiments/` | a model that only names existing lines cannot invent text | · |
| A3.14 | tick boxes and blank fields by counting ink: a box is ticked, empty or unclear; a field is filled, empty or absent | `mohar/box.rs` | three answers, never a guess | · |
| A3.15 | how readable is this region: contrast, stroke width and blur in whole numbers, stored with the value. Below the bar it is "found, not read" before any model runs | `kagaz/legible.rs` | a pixel measure can grade blur; a reader cannot | · |
| A3.16 | tables: rows and columns from ruled lines and gaps, merged cells kept, each cell a region | `rekha/table.rs` | a table is geometry before it is text | · |

## A4. The verdict

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| A4.1 | hard gates, then an integer scorecard | `akriti-engine/verdict.rs` | combining without voting | · |
| A4.2 | one threshold with a stated error rate (exp) | `verdict.rs`, L6.5 | what the guarantee does not cover | · |
| A4.3 | one audit draw, three proofs | `audit.rs` | storage, re-run, error rate | · **NEW** |
| A4.4 | say what the check cannot see | `verdict.rs`, docs | honest limits | · |
| A4.5 | a held-back value says why, from a closed list set by the check that failed: not on the page, field is empty, ink unreadable, sources disagree, not our script, wrong kind of page. The best guess is kept beside it, marked as not accepted, with the next step | `verdict.rs`, `record.rs` | a refusal is information | · |

## A5. Outputs and service

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| A5.1 | a receipt per line | `akriti-engine/receipt.rs` | L2.7 reused | · |
| A5.2 | the `.akriti` bundle with a hash-tree root | `bundle.rs` | | · |
| A5.3 | corrections as a chained record | `corrections.rs` | nothing is overwritten | · |
| A5.4 | service: a document in, blocks out | `akriti-serve/` | jobs and status | · |
| A5.5 | service: evidence for one block | `akriti-serve/` | | · |
| A5.6 | service: check a claimed line | `akriti-serve/` | the server prepares, the laptop verifies | · |
| A5.7 | service: corrections and bundle | `akriti-serve/` | | · |

## A6. Workbench and LibreOffice

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| A6.1 | evidence card: crop, rivals, each friend's reading | `apps/workbench/` | showing why | · **NEW** |
| A6.2 | keyboard-first review and correction | `apps/workbench/` | | · |
| A6.3 | audit sampling of accepted blocks | `apps/workbench/` | honest calibration | · |
| A6.7 | a long document stays smooth: only the lines on screen are built, and page images are cut into tiles kept in a cache | `apps/workbench/` | do only the work that can be seen | · |
| A6.8 | a speed test for every key in review, with a stated limit | `tests/` | speed is a test, not a hope | · |
| A6.4 | LibreOffice itself: open a scan as a document (C++, LibreOffice style) | LibreOffice core patch | calling our library from LibreOffice | · |
| A6.5 | LibreOffice itself: each paragraph keeps its place on the page | LibreOffice core patch | provenance in ODF | · |
| A6.6 | LibreOffice itself: hover a paragraph, see the scan and its evidence | LibreOffice sidebar | the workbench inside the editor | · |

## A7. Later

| ID | Work | Status |
|---|---|---|
| A7.1 | old fonts decoded once per font; a font is known by a hash of its glyph shapes, not by its name | · |
| A7.2 | decide once per shape, with a guard on small marks | · |
| A7.3 | is this scan readable at all? | · |
| A7.4 | check codes in the footer of pages we write | · |
| A7.5 | language packs beyond Hindi | · |
| A7.6 | what is on the page and where: measure candidates for finding regions (exp). Scored at a loose overlap and a strict one (0.95), because a box that is a little loose cuts off a matra. Bars for research only, never shipped: Mirage and NVIDIA's LocateAnything-3B | · |
| A7.7 | the small tier in FilterTube: read a thumbnail in the browser and help blur or hide it. Older plan: [akriti-filtertube-local-vlm-plan.md](akriti-filtertube-local-vlm-plan.md) | · |
| A7.8 | the small tier in Collabora Office | · |
| A7.9 | land papers: parcel, khasra and khata numbers as checked fields | · |
| A7.10 | ask for a part: one table or one section by its label. Plain code selects it; no model rewrites it | · |

---

# DoKey

Repository `dokey` (to be created; Rust). One page on it: [projects/dokey.md](projects/dokey.md). **Added 2026-11-22** by Devansh's decision: DoKey is Vinti in miniature and is built before Vinti. Its record is Vinti's log, version 0, and lives in `lipi` as the crate `bahi`.

It needs L2.1 to L2.11 and L3.3 (the calendar, for D2.5) first. It does not need the rest of L1.

## D0. Workshop

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| D0.1 | start the repository: licence, readme, a copy of the constitution | repo root | one rulebook, many repositories | · |
| D0.2 | workspace, pinned toolchain, lints, justfile, commit hook | repo root | the same checks everywhere | · |
| D0.3 | use the local `lipi` by path | `Cargo.toml` | sharing a core without publishing it | · |
| D0.4 | real keys never enter the repository or an agent's session; tests use stand-ins, and one file lists every secret and where it lives | repo root | a key an agent cannot read cannot leak | · |

## D1. The record (Bahi, version 0, in `lipi`)

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| D1.1 | an entry: kind, author's key, hash of the entry before it, hash of the body, signature | `lipi/crates/bahi/src/entry.rs` | what must sit inside the signed bytes | · |
| D1.2 | append an entry to a file, with one writer | `bahi/src/log.rs` | why order has one owner | · |
| D1.3 | read the log back and check every entry from the first | `bahi/src/verify.rs` | replay | · |
| D1.4 | one root over all entries, and a proof that one entry is under it | `bahi/src/root.rs` | L2.4 reused | · |
| D1.5 | cut the file at every byte, reopen, and lose nothing that was acknowledged | `bahi/tests/` | crash safety | · |
| D1.6 | a receipt: check one entry with only the receipt and the root | `bahi/src/receipt.rs` | checking without trusting the server | · **NEW** (placement) |
| D1.7 | rebuild all state by replaying the log | `bahi/src/replay.rs` | one source of truth | · |

## D2. Two keys: agree, then change only by agreeing again

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| D2.1 | a signing key made in the phone's browser, enrolled by an entry. The browser may delete it: Safari clears a site's storage after seven unused days unless the app is on the Home Screen. D2.8 is the way back | `crates/dokey-engine/src/key.rs` | a key that never leaves the device | · |
| D2.2 | propose: one person signs the terms (rent share, deposit, notice days, rules). On screen it is a "flatmate agreement"; it does not replace the lease with the landlord | `src/deal.rs` | typed terms; money in whole paise | · |
| D2.3 | accept: the other signs the same bytes; the deal is live only with both | `src/deal.rs` | Corda's rule in ten lines | · |
| D2.4 | a change is a new version that names the old one, live when everyone affected has signed | `src/deal.rs` | nothing is edited, only replaced | · |
| D2.5 | notice to leave, with the date sum shown | `src/deal.rs` | whole-number dates (L3.3) | · |
| D2.6 | "who agreed to what, and when", from the log alone | `src/history.rs` | the record answers the dispute | · |
| D2.7 | random proposals, acceptances and changes: no deal is ever live with a signature missing | `tests/` | testing a rule, not an example | · |
| D2.8 | a lost key: after signing in again, a new key is enrolled by an entry and the old one is retired. What the old key signed stays valid | `src/key.rs` | a key can be lost; the person must not be | · |
| D2.9 | a new key may change a live deal only after one flatmate on that deal vouches for it, or after a stated wait; every flatmate is told at once | `src/key.rs` | a stolen SIM must not be able to rewrite a deal | · |
| D2.10 | a browser that cannot make this kind of key gets a plain page saying so, and the count is recorded. No second signing path in version 1; the pilot's count decides whether one is built | `dokey-serve/src/pages/` | measure before adding a weaker path | · |

## D3. Splitting costs

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| D3.1 | an expense: who paid, how much in paise, who shares it | `src/split.rs` | | · |
| D3.2 | the odd paisa goes by a fixed rule | `src/split.rs` | why money is never a decimal | · |
| D3.3 | a repeating pool for some of the flat (milk, the cook) | `src/split.rs` | | · |
| D3.4 | what each pair owes, from the log | `src/balance.rs` | | · |
| D3.5 | settle everyone by pairing the largest debt with the largest credit, again and again: never more payments than people minus one | `src/settle.rs` | a simple rule with a bound you can prove by hand | · |
| D3.6 | an expense is an entry; a correction is a new version its sharers approve | `src/split.rs` | D2.4 reused | · |
| D3.7 | "paid", marked by the payer and confirmed by the receiver | `src/settle.rs` | a fact both sides signed | · |
| D3.8 | the true fewest payments, by trying every grouping, for flats of up to ten | `src/settle.rs` | hard in general, easy when the numbers are small | · |

## D4. People and matching

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| D4.1 | sign in with a one-time code sent by SMS, with limits on how often one number or one address may ask. The SMS sender must be registered first (D7.4) | `crates/dokey-serve/src/auth.rs` | sessions | · |
| D4.2 | the profile sheet: typed fields, each with how it was given | `src/profile.rs` | Vinti's case sheet in small | · |
| D4.3 | dealbreakers: hard filters that work both ways | `src/filter.rs` | Vinti's ready pass in small | · |
| D4.4 | preferences: a whole-number score with stated weights | `src/score.rs` | a score anyone can recompute | · |
| D4.5 | someone with a room and someone without are different shapes | `src/profile.rs` | two-sided matching | · |
| D4.6 | today's few matches, the same on replay | `src/daily.rs` | no randomness without a recorded seed | · |
| D4.7 | like or comment on one answer; when both do, a chat opens | `src/like.rs` | | · |
| D4.8 | chat: store, deliver, and fade after 14 quiet days | `dokey-serve/src/chat.rs` | | · |
| D4.9 | signals from the log: replies within a day, unmatches politely | `src/signal.rs` | facts, not ratings | · |

## D5. Screens (one program serves every page)

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| D5.1 | our own HTTP/1.1 listener, on the same machine only | `dokey-serve/src/http.rs` | what a web server really does | · |
| D5.2 | a page is a Rust function that returns HTML | `dokey-serve/src/page.rs` | Vinti's screen pattern | · |
| D5.3 | the questions page | `dokey-serve/src/pages/` | | · |
| D5.4 | today's matches and a profile | `dokey-serve/src/pages/` | | · |
| D5.5 | the chat page | `dokey-serve/src/pages/` | | · |
| D5.6 | the flat: the deal, the costs, who owes whom | `dokey-serve/src/pages/` | | · |
| D5.7 | the public receipt checker | `dokey-serve/src/pages/` | checking with no login | · |
| D5.8 | add to the home screen; usable on a weak connection. On iPhone this is asked before the key is made, because storage and notifications both depend on it | `dokey-serve/` | | · |
| D5.9 | a speed test for every action | `tests/` | the 400 ms limit | · |
| D5.10 | notifications by the browser's standard push, sent by our server; no Firebase kit. On iPhone it works only from the Home Screen | `dokey-serve/src/push.rs` | a message sealed for one device | · |

## D6. Trust and safety

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| D6.1 | a room cannot be listed with an answer missing; a photo is required; it expires in 30 days | `src/listing.rs` | no "the owner will decide" | · |
| D6.2 | phone numbers are never shown | `dokey-serve/` | | · |
| D6.3 | report and block; a report goes to a queue, never to a profile | `src/report.rs` | | · |
| D6.4 | the screen for whoever answers reports; each decision is an entry with its reason | `dokey-serve/src/pages/` | a decision about a person leaves a record | · |
| D6.5 | consent is an entry: what was agreed to, which version of the notice, and when. Asked before the Aadhaar scan and before the phone's location | `src/consent.rs` | consent you can show later | · |
| D6.6 | unpack Aadhaar's QR: a long decimal number to bytes, then our own gzip unpacking, then the fields | `src/aadhaar/unpack.rs` | how gzip packs bytes | · |
| D6.7 | check the QR's signature offline. It is RSA with SHA-256, not Ed25519: an audited library, with its own decision record. UIDAI's certificates change over the years, so each is kept with its dates | `src/aadhaar/verify.rs` | the strongest check is a signature | · |
| D6.8 | is the holder the owner? The signed QR carries digits (or a hash) of the mobile number registered with the card; they must match the number that just signed in. No face model. The label says exactly what was checked: "card checked, phone matches" | `src/aadhaar/holder.rs` | a photocopy has no SIM | · **NEW** (placement; format to be confirmed on our own cards) |
| D6.9 | what is kept: "card checked", "phone matches", the gender only if the person asks for women-only matching, and one keyed hash so one person holds one account. Never the number, the photo or the QR data. Lawyer first | `src/aadhaar/keep.rs` | keep the answer, not the evidence | · |
| D6.10 | women-only: a woman who asks for it is shown only to women whose card was checked, enforced in the D4.3 filter and tested with random profiles | `src/filter.rs` | a safety rule is tested as a rule | · |
| D6.11 | delete: hidden at once, the minimum kept for the stated period, then erased. A ban or an upheld report stays tied to the keyed hash for that period, so deleting and returning does not clear it. Nothing else is tied back | `src/erase.rs` | | · |
| D6.12 | photos as write-once files named by their hash, on the server's own disk; made small in the phone's browser first, which also drops the location data. No video in version 1 | `crates/daftar/` | Vinti's file store in small | · |
| D6.13 | a room photo taken in the app: the phone is asked where it is at that moment, and only "inside the listed area: yes or no" is kept. Weak evidence, and labelled as such | `src/listing.rs` | ask once, keep the least | · |

## D7. Pilot

| ID | Work | Status |
|---|---|---|
| D7.1 | one small server, the host's web server in front, two disks | · |
| D7.2 | a backup and restore drill | · |
| D7.3 | counts from the log: sign-ups, matches, deals signed, by area | · |
| D7.4 | privacy notice, terms and a named grievance officer, checked by a lawyer; the company is registered; the SMS sender is registered | · |
| D7.5 | one area goes live, as a web app added to the home screen | · |
| D7.6 | a Play Store listing: a thin Android shell around the same pages. It follows going live and does not hold it up | · |

## D8. Later

| ID | Work | Status |
|---|---|---|
| D8.1 | Shruti: speak your habits; each field is shown for you to confirm (needs S6.11) | · |
| D8.2 | aKriti: read a rent agreement into the deal's terms; you confirm | · |
| D8.3 | a city feed of structured posts that expire | · |
| D8.4 | viewing slots and a planner for a day of viewings, with a safety check-in: a trusted contact is told if you do not tap "I'm fine" | · |
| D8.5 | after living together: each flatmate confirms the other's habits, as facts both signed. Reviews in words wait for a lawyer | · |
| D8.6 | typical rent for an area, from listings | · |
| D8.7 | co-renters: two people who search together as one side | · |
| D8.8 | the official face check through the Aadhaar app, once the company is registered with UIDAI for it | · |

---

# Vinti

Repository `vinti` (private, Rust; decision arch-0006). It shares the core, the record formats and the test vectors with the others through `lipi`.

**Rewritten 2026-11-17** to follow the design of record, [projects/vinti-architecture.md](projects/vinti-architecture.md). Vinti is a pre-processor for courts. The earlier plan (a Go node, a witness network and a live judge draw first) is replaced.

Names used below: **Niyam** is the rules and their signed tables, **Bahi** the log, **Daftar** the file store, **Panch** the network.

## V0. Measure, with no code (can start any time)

| ID | Work | Decides | Status |
|---|---|---|---|
| V0.1 | three courtrooms, five days each: was each matter heard, and why not | whether the ready pass is built (it needs the reason on record five working days earlier for 15% of matters called) | ▶ |
| V0.2 | replay 100 public case histories by hand against the 35 events | whether events can be derived (it needs 70% of rows) | · |
| V0.3 | fill the case sheet for 30 files with a stopwatch | whether the sheet needs a reader (not if the median is 90 seconds or less) | · |
| V0.4 | the size of a real scanned page and its preview | every first-page timing | · |
| V0.5 | share of files a judge opens that were on last night's cause list | whether fetching ahead stays (it needs 80%) | · |
| V0.6 | count the land cases in the pilot court's own civil list | whether a land-records connector is worth building | · |

## V1. Study

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| V1.0 | protocol model: 17 flaws found and fixed | `sim/vinti-protocol/` | | ✓ run (not product code) |
| V1.0b | draw simulation: nine mechanisms compared | `sim/vinti-allocation/` | | ✓ run (not product code) |
| V1.0c | court model: 363 court-years; its gains were later found overstated | `sim/docket-twin/` | a model with invented rates proves little | ✓ run (not product code) |
| V1.1 | run the protocol model; read three attack traces | `docs/course/` | which rule closes each attack | · |
| V1.2 | court-data study: does anything beat case type, court and stage? (exp) | `python/` | censoring | · |

## V2. The case sheet and the rules (one laptop, no network)

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| V2.1 | workshop: constitution copy, checks, hook | repo root | | · |
| V2.2 | the case sheet: 26 common fields, each with its source and how it is known | `crates/vinti-engine/src/sheet.rs` | a typed record | · |
| V2.3 | up to 9 fields per case class, as a signed table | `crates/niyam/` | rules as data | · |
| V2.4 | a signed court calendar: holidays, vacations, leave | `crates/niyam/` | our own time | · **NEW** |
| V2.5 | one limitation rule, versioned; the deadline with its steps shown | `crates/niyam/` | integer dates | · |
| V2.6 | the court's defect checklist as a signed table; it only flags | `crates/niyam/` | flag, never refuse | · |
| V2.7 | the 35 events and 9 stages; derive events from a case history | `crates/vinti-engine/src/event.rs` | V0.2 as a test | · |

## V3. The four passes

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| V3.1 | the work table: about 280 rows by case type and stage, each marked measured or estimated | `crates/niyam/` | an estimate that states its basis | · |
| V3.2 | work left in judge-minutes, integer only | `src/pass/work.rs` | a pass over one record | · |
| V3.3 | ready: four missing papers raise it; sixteen other reasons are labels | `src/pass/ready.rs` | why only four | · **NEW** (placement) |
| V3.4 | groups: a signed, reversible entry with a lead case and followers | `src/pass/group.rs` | no matching by machine | · |
| V3.5 | one event recomputes one case | `src/recompute.rs` | recompile only what changed | · |
| V3.6 | feedback: actual time corrects the shared table; inputs checked for drift | `src/feedback.rs` | never per judge | · |
| V3.7 | same inputs, same outputs on Mac and x86 | `tests/` | replay | · |

## V4. The plan

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| V4.1 | the diary of a judge's sitting minutes | `src/plan/diary.rs` | booking minutes, not counting cases | · |
| V4.2 | every case keeps a firm date: hold, warn, never invent | `src/plan/date.rs` | a summons must name a date | · |
| V4.3 | the proposed list, five working days ahead | `src/plan/list.rs` | | · |
| V4.4 | a dry run: list every case a change would move | `src/plan/dry_run.rs` | plan before sign | · |
| V4.5 | only a signed entry changes a date, a list, a group or a judge | `src/plan/sign.rs` | the court decides | · |
| V4.6 | publish the share of proposals kept as first proposed | `src/plan/report.rs` | Moldova's lesson | · |
| V4.7 | a one-page sheet of adjournments and reasons for each court | `src/plan/report.rs` | Kenya's trial | · |

## V5. The record: Bahi and Daftar

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| V5.1 | fix three things in a decision record: how a file is named, the entry layout with the author's signature, one key per file | `docs/decisions/` | names cannot change later | · |
| V5.2 | an entry: fixed layout, with how its fact is known | `crates/bahi/` | sealed, recomputed, seen, told | · |
| V5.3 | the add-only log, with one writer thread | `crates/bahi/` | why one writer | · |
| V5.4 | one tree function from a chunk to the case to the court | `crates/bahi/` | L2 reused | · |
| V5.5 | write-once files named by their hash, one folder per case | `crates/daftar/` | | · |
| V5.6 | each file sealed with its own key | `crates/daftar/` | audited cryptography | · |
| V5.7 | rebuild every index from the log | `crates/bahi/` | one source of truth | · |
| V5.8 | the hash report and proof file; verify with no network | `crates/bahi/` | what a receipt is and is not | · **NEW** (placement) |
| V5.9 | no receipt before the entry is on two disks | `crates/daftar/` | | · |
| V5.10 | a simulated disk, and a real one with the plug pulled | `tests/` | acknowledged filings lost must be 0 | · |

## V6. The network: Panch

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| V6.1 | the child dials the parent: four calls | `crates/panch/` | why so few calls | · |
| V6.2 | a message is an entry with an address | `crates/panch/` | the log is the outbox | · |
| V6.3 | a link is connected, weak or dark | `crates/panch/` | working when cut off | · |
| V6.4 | fetch tonight what tomorrow's signed cause list names | `crates/panch/` | hoarding | · |
| V6.5 | the supervising court replays and countersigns; the root carries counts and judge-hours | `crates/panch/` | checked along the hierarchy | · **NEW** (placement) |
| V6.6 | copies and keys kept apart | `crates/panch/` | no court can read another's file alone | · |
| V6.7 | calling a record by a judge's signed entry | `crates/panch/` | authority as signed data | · |
| V6.8 | the district reading machine: its own key, pages granted job by job | `crates/panch/` | | · |
| V6.9 | simulation: replay the model's attacks against the real code | `tests/` | the model becomes the test | · |
| V6.10 | one daily hash to the National Blockchain Framework, with a sponsoring court | `crates/panch/` | fitting what exists | · |

## V7. Connectors and reading (Beside mode)

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| V7.1 | a read-only connector keyed by CNR | `crates/vinti-fetch/` | nothing is written into the court's software | · |
| V7.2 | a person types, aKriti reads the same field, and only "these differ" comes back | `crates/vinti-engine/` | why aKriti never fills a field | · |
| V7.3 | several readers that do not see each other; a heavier re-read only on disputed fields | `crates/vinti-engine/` | vote, not debate | · |
| V7.4 | "found, not read" for handwriting and scripts aKriti cannot read | `crates/vinti-engine/` | saying what it cannot see | · |

## V8. Screens

One program serves every screen. Every action has a tested limit of 400 ms, or shows progress at once.

| ID | Commit | Where | Teaches | Status |
|---|---|---|---|---|
| V8.1 | public verify page: check a receipt | `crates/vinti-serve/` | checking with no login | · |
| V8.2 | party and advocate: my cases, pre-check, file, receipts | `crates/vinti-serve/` | | · |
| V8.3 | registry desk: the queue with flags, one defect notice | `crates/vinti-serve/` | | · |
| V8.4 | judge's desk: today's list, the case sheet, the papers with evidence on hover | `crates/vinti-serve/` | aKriti's viewer reused | · |
| V8.5 | judge's desk: dictate and sign an order | `crates/vinti-serve/` | speech as a Vinti feature | · |
| V8.6 | head of a court: lanes, work in judge-hours, proposed lists | `crates/vinti-serve/` | | · |
| V8.7 | supervising court: verified counts; call for a record | `crates/vinti-serve/` | | · |
| V8.8 | a speed test for every screen action | `tests/` | the 400 ms limit | · |

## V9. Pilot, then the rest

| ID | Work | Status |
|---|---|---|
| V9.1 | two courts and a supervising court on laptops: the whole pipeline and the tree | · |
| V9.2 | one district with its High Court's computer committee, in Beside mode, reading only | · |
| V9.3 | Whole mode: filing, scrutiny, notices, orders and lists. It covers what DRISTI gives the Kollam court, with no code or dependency taken | · |
| V9.4 | the company product: the same engine on a company's own machines, countersigned by the other party | · |
| V9.5 | the judge draw, auditing an existing allocation in shadow mode, with a partner | · |

---

## What decides the path

| After | We learn | It can change |
|---|---|---|
| S1 | how far other models get on Hinglish, as the bar our own model must beat | the size of the accurate tier; S4.5, S4.7 |
| S6.7 | how small a checker can be | all of A2 |
| A2.6 | whether pixel checks can replace most of the neural check | L6, A2, the size of the trusted code |
| V0.1 | why matters are not heard, and whether the reason was on record | whether the ready pass (V3.3) is built |
| V0.2, V0.3 | whether events can be derived, and whether reading saves time | V2.7 and V7 |
| V1.2 | whether anything beats case type, court and stage | the work table (V3.1) |
