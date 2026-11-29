# Build plan: what, where, in what order

**Date:** 2026-11-17. **Status:** active. Motto: account for every bit. Short version: [START-HERE.md](START-HERE.md). Reasoning: [master spec](master-spec-2026-11.md). Order of lessons: [learning ladder](learning-ladder.md).

**How we work.** An agent writes most of the code. Every commit is small, teaches one idea, and is not merged until Devansh can explain it and has worked one input through by hand (constitution §4). The history is the course.

---

## 1. The shape of each product

Shruti and aKriti have the same four layers. Only the bottom two are large.

```text
4. App          Mac dictation app · document workbench · LibreOffice extension
3. Service      a small program on your own machine that answers web requests
2. Engine       the product's own logic (renderer, checker, friends)
1. Core         lipi-core: text, numbers, integer maths, hashes, receipts
```

- **Layers 1 and 2 are libraries.** They have no screen, no network and no files of their own. This is what makes them testable and reusable.
- **Layer 3 wraps the library** so that anything can call it.
- **Layer 4 is thin.** It draws and listens; it decides nothing.

Vinti is a fifth thing: a node for each court. It calls aKriti to check the fields a person types, uses speech for dictation and read-back, and reuses aKriti's viewer. Its design is in [projects/vinti-architecture.md](projects/vinti-architecture.md).

**Two tiers of every model (from Devansh's ruling of 2026-11-16).** Accuracy comes before size. An accurate tier serves Vinti and courts. A small tier serves LibreOffice, Collabora Office, FilterTube and phones. Both run on one Rust runtime, so layers 1 to 3 are built once.

---

## 2. How an API works, from first principles

You asked how products like Claude or X are offered as APIs. The idea is small.

1. **A program runs and waits.** It holds the model in memory. This is the *server*.
2. **Another program sends it a message** over HTTP, the same protocol a browser uses. The message names an address (`POST /v1/messages`) and carries a body in JSON.
3. **The server does the work and sends JSON back.** For long answers it sends pieces as they are ready. That is *streaming*.
4. **A key in the request says who is asking,** so the server can refuse strangers and count usage.
5. **The address has a version** (`/v1/`), so old programs keep working when the service changes.
6. **An SDK is a small library** that builds those messages for you. It adds no power; it saves typing.

A cloud API and a local one differ only in where the server runs. Ours runs on your own machine at an address like `http://127.0.0.1:7411`, so nothing leaves the computer. The same program can run on an organisation's server; that is the server tier.

**Our three ways in, from closest to furthest:**

| Way in | For | Example |
|---|---|---|
| **Library call** | code in the same program (the app itself; Rust, and other languages through a small C interface) | `check_line(image, text) → receipt` |
| **Local service** | any other program on the machine: LibreOffice, a browser page, a script | `POST /v1/documents` |
| **Receipt file** | another system later: Vinti, an auditor | a `.akriti` bundle or a transcript receipt |

**Planned endpoints (version 1):**

| Shruti | Does |
|---|---|
| `POST /v1/transcriptions` | a recording in, text out. Shaped like the common industry endpoint so existing tools can use it unchanged. |
| `GET /v1/stream` (WebSocket) | live audio in; words out as tentative, settling, committed |
| `POST /v1/render` | re-render existing words in another script or spelling |
| `PUT /v1/vocabulary/{scope}` | load a word list for one session or case |
| `POST /v1/speak` | text in, audio out (later) |
| `GET /v1/receipts/{id}` | the receipt for a transcript |

| aKriti | Does |
|---|---|
| `POST /v1/documents` | a PDF or image in; a job id out |
| `GET /v1/documents/{id}` | status, then blocks with boxes, text, verdicts |
| `GET /v1/documents/{id}/blocks/{n}/evidence` | the crop, the rivals, each friend's reading |
| `POST /v1/check` | a line image and a claimed text in; a verdict and receipt out |
| `POST /v1/documents/{id}/corrections` | a person's correction, recorded |
| `GET /v1/documents/{id}/bundle` | the `.akriti` bundle |

Rules for both: JSON in and out; integers for every number that is hashed; errors as `{code, message}`; the schema lives in `schemas/` and the types are generated from it.

---

## 3. Where things live

**Decided direction, 2026-11-11:** separate repositories. Shruti and aKriti are public; Vinti is private while it is being built.

| Repository | Visibility | Holds |
|---|---|---|
| `lipi` (new; name to confirm) | public | the shared core: text, numbers, integer maths, hashes, receipts, schemas, test vectors, the constitution |
| `shruti` | public | Shruti's engine, service and apps |
| `akriti` | public | aKriti's engine, service, workbench, LibreOffice extension |
| `vinti` | private | the engine (case sheet, passes, plan), Bahi, Daftar, Niyam, Panch and the screens (Rust) |

**Why a fourth repository.** Shruti and aKriti both need the core, and neither should depend on the other. A small core repository is the clean way to share it.

**How to avoid version-bump pain.** While you work, the four repositories sit side by side on disk and each product points at the local core with a path override. A change to the core is tested in Shruti at once. A tagged version is needed only when a product is released.

**What Vinti shares.** The public core in `lipi`, the record formats and the test vectors. Its own source stays private while it is built.

**A note on "private for safety".** Keeping Vinti private during development is sensible. Its safety must not depend on the code staying secret, though: a court record that anyone can re-check needs the checking rules to be open to audit eventually. Keys, deployments and operations stay private always.

```text
lipi/
  CONSTITUTION.md  AGENTS.md  STATE.md  GLOSSARY.md  CHANGELOG.md
  justfile  Cargo.toml  rust-toolchain.toml  deny.toml
  crates/
    lipi-core/        text, numbers, canonical form, hashes, receipts      (layer 1)
    lipi-align/       integer alignment and the one-pass swap check        (layer 1)
    lipi-fst/         small weighted state-machine engine                  (layer 1)
    lipi-ffi/         C interface and WebAssembly build; only place for unsafe
    xtask/            repository chores written in Rust
  packs/              one folder per language (see section 8)
  schemas/            the API and receipt formats; source of truth
  testdata/vectors/   inputs with known answers, shared by every language

shruti/
  crates/shruti-engine/   text states, renderer, vocabulary, numbers       (layer 2)
  crates/shruti-serve/    local service                                    (layer 3)
  apps/shruti-mac/        dictation app                                    (layer 4)
  python/                 training and experiments only; never shipped
  experiments/            EXP-NNNN cards with kill thresholds

akriti/
  crates/akriti-engine/   friends, checker, scorecard, bundle              (layer 2)
  crates/akriti-serve/    local service                                    (layer 3)
  apps/workbench/         document review in the browser                   (layer 4)
  libreoffice/            extension code, LibreOffice style
  python/  experiments/

vinti/   (Rust, private)
  crates/vinti-engine/    case sheet, four passes, plan, events
  crates/niyam/           rules and their signed tables
  crates/bahi/            the add-only log and its tree
  crates/daftar/          write-once files named by hash
  crates/panch/           the network: four calls, countersigning
  crates/vinti-fetch/     read-only connectors keyed by CNR
  crates/vinti-serve/     one program that serves every screen
```

Each product repository carries a copy of the constitution with a version line, and the same `justfile` commands.

**Stage 0 and Stage 1 happen in `lipi`.** Stage 2 onward happens in `shruti`.

---

## 4. Stages

Each stage ends with something that works and one thing that is new.

| Stage | Weeks | You end with | New in this stage | Exit test |
|---|---|---|---|---|
| **0. Workshop** | 1 | rules, tools, an empty workspace that passes its checks | — | `just check` passes on a fresh clone |
| **1. Shared core** | 1–3 | `lipi-core`: Hindi text handled correctly, canonical form, hashes, receipts | names and tests built from Unicode's own data | the same answers on Mac, Linux x86 and Linux ARM |
| **2. Hearing** | 3–5 | measurements of other models on your own speech, as the bar to beat | the first published script-neutral Hinglish numbers | the bar for our own model is written down |
| **3. Writing your way** | 5–8 | the renderer: each word in your script and spelling | per-word script choice; the Hindi numbers table | beats per-word transliteration on simulated users |
| **4. Shruti app** (own runtime first) | 8–15 | a Mac app that types into any window, and LibreOffice dictation | effort-to-correct as the measure; type-to-fix across scripts | you use it daily; five others for a week |
| **5. Speaking** | after our hearing model | read-aloud in our own voice | numbers read back so they cannot be misheard | read-back catches every planted number error |
| **6. Your own models** | 14–22 | a small model trained by you; the integer check | detection against checker size | same verdict on Mac and x86 |
| **7. aKriti** | 22–34 | the viewer, the 60-page set, the checker, the seven friends | ink counts as a check; error rate you can state | the stated error rate holds on fresh pages |
| **8. Vinti** | measurements any time; main after 34 | the engine on one laptop; then the record and the network | the supervising court replays and countersigns; a receipt that verifies with no network | three measurements in real courts; then two courts and a supervising court on laptops |

**What decides the path.** Stages 2 and 6 are measurements. Their results can change the stages after them, so later stages are planned at stage level and get their commit lists when reached.

---

## 5. Commit plan: stages 0 to 2

The full map of every stage and commit for all four repositories is [roadmap.md](roadmap.md). This section keeps the first stages with their "explain" questions.

One line is one commit. "Explain" is the question you should be able to answer before it merges.

### Stage 0: workshop (repository `lipi`)

Done on 2026-11-11: ten commits on branch `stage-0-workshop`, waiting for explain-back.

| # | Commit | Files | Explain |
|---|---|---|---|
| 0.1 | `docs: adopt the constitution` | `CONSTITUTION.md`, `docs/decisions/0001-repository-shape.md`, `0002-naming.md` | Why does a name need a unit? |
| 0.2 | `build: workspace root and pinned toolchain` | `Cargo.toml`, `rust-toolchain.toml` | What breaks if two machines use different compilers? |
| 0.3 | `build: workspace lints` | `Cargo.toml` | Why can a decimal number change a hash? |
| 0.4 | `build: justfile with check and check-fast` | `justfile` | What exactly does the automatic check run? |
| 0.5 | `build: commit template and hook` | `.gitmessage`, `.githooks/commit-msg` | What does the hook reject? |
| 0.6 | `ci: run the checks on Linux x86 and ARM` | `.github/workflows/check.yml` | Why two kinds of machine? |
| 0.7 | `build: licence and advisory check` | `deny.toml` | Which licences may we ship? |
| 0.8 | `docs: glossary with the unit list` | `GLOSSARY.md` | Byte, code point, akshara: three counts of one word. |
| 0.9 | `docs: state file and agent guide` | `STATE.md`, `AGENTS.md` | What must an agent read first? |

### Stage 1: shared core (repository `lipi`, `crates/lipi-core/`)

Under the own-implementation rule, normalisation is our own code built from Unicode's data files, so the first planned commit became four. ✓ marks commits that exist on branch `stage-1-core`. The known-answer test is Unicode's own conformance file, which replaces the planned vectors commit for this module.

| # | Commit | Files | Explain |
|---|---|---|---|
| 1.1 ✓ | `data: pin the Unicode 18.0 data files` | `data/unicode/18.0.0/` | Why keep a pinned copy inside the repository? |
| 1.1b ✓ | `build: generate the normalisation tables from Unicode's data` | `crates/xtask/`, `src/tables.rs` (generated) | Why review the generator and not the generated file? |
| 1.1c ✓ | `feat: decompose text to its canonical parts (NFD)` | `src/normalize.rs`, `tests/normalization_conformance.rs` | Why do two marks sometimes swap places? |
| 1.2 ✓ | `feat: compose text to its normal form (NFC)` | `src/normalize.rs` | Why does the normal form split क़ into two code points? What is blocking? |
| 1.3 | `build: generate the Devanagari class table from Unicode data` | `xtask/`, `src/class_table.rs` (generated) | Why generate it and not type it? |
| 1.4 | `feat: akshara grammar as a state machine` | `src/akshara.rs` | Draw the machine. Which inputs never reach an accepting state? |
| 1.5 | `feat: flag marks with no letter to sit on` | `src/akshara.rs` | Why was "क ि" missed in the draft? |
| 1.6 | `test: compare with Unicode's own clusters` | `tests/differential.rs` | Where do the two disagree, and who is right? |
| 1.7 | `feat: one exact byte form for a record` | `src/canonical.rs` | List six ways two honest machines produce different bytes. |
| 1.8 | `fix: refuse duplicate keys and oversized integers` | `src/canonical.rs` | Why is a loud error better than a silent fix here? |
| 1.9 | `feat: hash tree root and inclusion proof` | `src/merkle.rs` | Why do leaves and nodes get different first bytes? |
| 1.10 | `feat: consistency proof` | `src/merkle.rs` | What does a witness learn from it? |
| 1.11 | `feat: salted commitment` | `src/commit.rs` | How would you guess a hashed case number? |
| 1.12 | `feat: receipt type, version 1` | `src/receipt.rs`, `schemas/receipt.v1.json` | Which fields does Vinti need, and why are they all integers or hashes? |
| 1.13 | `feat: number checks (mod 97, PAN, dates)` | `src/checks.rs` | Why does an ordinary check digit miss 29 → 39? |
| 1.14 | `perf: benchmark akshara splitting` | `benches/akshara.rs` | What is the number to beat? |
| 1.15 | `perf: split without allocating` | `src/akshara.rs` | Where did the time go before? |
| 1.16 | `build: C interface and WebAssembly build` | `crates/lipi-ffi/` | Why is this the only crate allowed to use `unsafe`? |

Tag `ch01-core` when 1.16 passes.

### Stage 2: hearing (repository `shruti`, `python/shruti_eval/`, `experiments/`)

| # | Commit | Files | Explain |
|---|---|---|---|
| 2.1 | `data: manifest for 30 minutes of my own dictation` | `data/manifests/own-dictation.json` | Sample rate, bit depth, mono. |
| 2.2 | `feat: word error rate with alignment` | `python/shruti_eval/wer.py` | Edit distance by hand on two sentences. |
| 2.3 | `feat: script-neutral error rate` | `python/shruti_eval/sn_wer.py` | Why is "kya" for "क्या" not a hearing error? |
| 2.4 | `exp: card for the base model on Hindi, Hinglish, own audio` | `experiments/EXP-0001/card.md` | What result would make us change the base? |
| 2.5 | `exp: result for EXP-0001` | `experiments/EXP-0001/result.json` | How much of the error was only script? |
| 2.6 | `exp: is the right word among the alternatives?` | `experiments/EXP-0002/` | Which later features depend on this? |
| 2.7 | `exp: share of Hindi errors that are vowel length` | `experiments/EXP-0003/` | |
| 2.8 | `exp: Hindi against English at 4-bit` | `experiments/EXP-0004/` | What does shrinking the numbers throw away? |
| 2.9 | `docs: what we measured` | `docs/reference/measurements.md` | |

Tag `ch02-hearing`. Stage 3's commit list is written after EXP-0001 and EXP-0002 report.

---

## 6. Seams fixed now, so Vinti fits later

| Seam | Fixed in | Why now |
|---|---|---|
| Receipt format, version 1 | commit 1.12 | Vinti stores receipts; changing them later breaks old records |
| One exact byte form | commit 1.7 | every hash depends on it |
| Known-answer vectors | commit 1.2 | every crate, and the browser build, must agree on the same bytes |
| Schema as the source of truth | stage 0 | the services, the apps and Vinti all generate from it |
| Every friend returns the same shape of reading | stage 7 | so one scorecard can combine them, and one can be removed |
| No clocks, no randomness, no decimals on any path to a hash | constitution Art. 9 | so a result can be re-run anywhere |

---

## 7. Our own implementation, and what that costs

Devansh's rule (constitution Art. 20): everything shipped is our own code. Open weights may be starting material, declared with their licence. Other projects are baselines in experiments only.

| Piece | What "our own" means | Cost (estimates) |
|---|---|---|
| **Runtime for the hearing model** | our own code that loads weights and runs them: the layers, the streaming cache, the decoder | about 4–8 weeks before the first releasable Shruti app; checked against a reference runtime in experiments |
| **Hearing weights** | our own, trained from scratch; no borrowed weights in Shruti (lipi decision 0004) | a from-scratch model needs thousands of hours of audio to approach large models; the first app waits for it |
| **Document drafter** | the one place open weights are allowed, in our own runtime; chosen by measurement at roadmap A1 | the checker is ours from scratch and small by design |
| **Vinti's log, file store and network** | our own Rust code following the published standards, not a library | about 4,200 lines for the first build by one estimate; our estimates have run 1.5 to 2 times low |
| **The voice** | our own, trained on open recordings; no outside voice ships | it waits for our own hearing model, which supplies the timing |
| **Cryptography** | never ours: hashes and signatures come from an audited library | which library is still to be chosen by test (arch-0008) |

**The agreed exceptions (Devansh, 2026-11-16):** open weights for aKriti's reader only; an audited cryptography library; the court's own web server as the network door; the Rust compiler, the operating system and the browser; public data; Python training tools that never ship; calling into LibreOffice.

**Training compute.** Training runs in Python on rented machines and never ships. One option read on 2026-11-17 is Hugging Face Jobs: one command starts a run, it is billed by the second, and a run is recorded as a command, an image and a machine type. Only open data goes there. Court papers and private speech never do.

**A ledger of every shipped file (constitution Art. 29; not built yet).** Each binary and model file is listed with its size, memory use, speed and the reason it exists. The build fails if one grows past its budget.

**Consequences for the stages:**
- Stage 2 (measuring) may run a borrowed engine, because it is an experiment.
- Stage 4 gains a first step: the hearing model runs in our own runtime and matches the reference output.
- A private prototype with a borrowed engine is allowed for learning what matters. It is not released.

**Already ours to build on:** TejOCR, Devansh's LibreOffice Writer extension, is the starting point for aKriti's LibreOffice side. The Vinti models in `LOCAL_DOCS/claude-finalization-2026-11-01/sim/` become Vinti's first tests.

---

## 8. Languages: not only Hindi and English

**Hearing is ours, so each language needs its own recordings.** Shruti takes no outside weights (2026-11-11). Open recordings exist for many Indian languages; each new language is a training run as well as a pack.

**Our layer is what is language-specific:** how a script splits into letter-blocks, how sounds map to spellings, number words, and which checks apply. So that layer is built as **language packs**, and the engine itself knows no language.

| A pack holds | Example for Hindi |
|---|---|
| letter classes, generated from Unicode's data | which code points are consonants, marks, joiners |
| rules between scripts | Devanagari ↔ Roman, with the dropped "a" |
| number words and their confusable pairs | उनतीस / उनतालीस |
| checks | PAN, GSTIN, dates |
| test vectors | known-answer cases |

**Why start with Hindi, English and Hinglish.** You can judge the output yourself, and every kill test needs a judge. A language nobody on the project can read cannot be tested honestly.

**Order after that, by how much carries over:**

| Next | Why |
|---|---|
| Marathi, Nepali, Sanskrit | same script as Hindi; mostly new word lists and rules |
| Urdu | the same speech as Hindi in a third script. The strongest demonstration that Shruti separates what was said from how it is written. |
| Gujarati, Punjabi, Bengali | sister scripts with the same letter-block structure; new class tables |
| Tamil, Telugu, Kannada, Malayalam | different structure in places; needs a native reader |
| Mixed speech elsewhere | Spanish with English, Tagalog with English, Arabic typed in Latin letters: the same problem, one spoken word with several written forms |

For a language with one script and little mixing, Shruti's layer adds less. There the product is the check, the receipts and the correction tools.

aKriti uses the same packs: its letter-block grammar and confusable pairs are per script.

**Three writing modes, one dial:**

| Mode | What it writes |
|---|---|
| Each language in its own script | "मैं कल court जाऊँगा" with court in Latin. This is what large cloud dictation does. |
| All Roman | "main kal court jaunga". How many people type Hinglish. |
| Yours | per word, learned from your corrections, and changeable afterwards |

The first two exist in other products. The third is Shruti's.
