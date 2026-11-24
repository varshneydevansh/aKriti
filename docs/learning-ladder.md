# Learning ladder

**Date:** 2026-11-11 (matches master spec v2). **Status:** active. Companion to the [master spec](master-spec-2026-11.md) and the [constitution draft](constitution-draft.md).

Each rung is one commit or a short run of commits teaching **one concept**. A rung is done when you can answer its "explain" question without looking at the code.

**How each rung goes:**
1. **Question:** what must become true?
2. **Read:** one source.
3. **By hand:** work a few examples on paper.
4. **Build:** the smallest version, in teaching-size commits.
5. **Measure:** against a baseline, with the kill threshold written first.
6. **Lesson:** one sentence in the commit message.

Rungs marked **(exp)** need an experiment card committed before the run.

---

## Stage 0: the workshop (week 1)

| # | Commit | Explain |
|---|---|---|
| 0.1 | `docs: adopt constitution draft` with decision records for repository shape and naming | Why does a name need a unit? |
| 0.2 | `build: add workspace root and pin the toolchain` | What breaks if two machines use different compilers? |
| 0.3 | `build: add workspace lints` (forbid unsafe; deny floats in the core) | Why can a float change a hash? |
| 0.4 | `build: add justfile with check and check-fast` | What exactly does CI run? |
| 0.5 | `build: add commit template and commit-msg hook` | What does the hook reject? |
| 0.6 | `ci: run just check on Linux` | |
| 0.7 | `build: add cargo-deny with a licence allow-list` | Which licences can we ship? |
| 0.8 | `docs: add GLOSSARY with the unit registry` | Byte, code point, akshara: three counts of one word. |

## Stage 1: `lipi-core` (weeks 1–3)

Start from an empty crate. The earlier draft in `crates/lipi-core` is an answer key with nine known bugs.

| # | Commit | Explain |
|---|---|---|
| 1.1 | `feat: check and convert text to NFC`, Unicode version pinned | Why does NFC split क़ into two code points? |
| 1.2 | `test: golden vectors run on three platforms` | What is a conformance vector? |
| 1.3 | `feat: classify Devanagari code points from Unicode data` | Why generate the table instead of typing it? |
| 1.4 | `feat: akshara grammar as a finite-state machine` | Draw the machine. Which inputs reach no accepting state? |
| 1.5 | `feat: flag orphan marks` (after a space, digit or danda) | Why did the draft miss "क ि"? |
| 1.6 | `test: compare with Unicode grapheme clusters` | Where do the two disagree, and who is right? |
| 1.7 | `feat: canonical JSON, integers only` | List six ways two honest machines produce different bytes. |
| 1.8 | `fix: reject duplicate keys and integers above 2^53` | Why is silent acceptance worse than an error? |
| 1.9 | `feat: Merkle root and inclusion proof` (RFC 6962) | Why prefix leaves with 0x00 and nodes with 0x01? |
| 1.10 | `feat: Merkle consistency proof` | What does a witness learn from it? |
| 1.11 | `feat: salted commitment for low-entropy fields` | How would you guess a hashed case number? |

**First optimisation exercises** (one commit each, each with a `Bench:` line):

| # | Exercise | Expect |
|---|---|---|
| 1.12 | Benchmark akshara segmentation on a 1 MB Hindi file | a number you can beat |
| 1.13 | Remove allocation from the hot loop (`segment_into`) | several times faster |
| 1.14 | Change the class table's layout | measure cache effects |

## Stage 2: hearing (weeks 3–5)

| # | Rung | Explain |
|---|---|---|
| 2.1 | Record 30 minutes of your own dictation; write a manifest with hashes | Sample rate, bit depth, mono. |
| 2.2 | `feat: compute a log-mel spectrogram`, fixed point | What does one frame of 10 ms hold? |
| 2.3 | `feat: word error rate with alignment` | Edit distance by hand on two sentences. |
| 2.4 | `feat: script-neutral error rate` | Why is "kya" vs "क्या" not a recognition error? |
| 2.5 | **(exp)** Run the Nemotron streaming base on Hindi, Hinglish and your own audio. Judge it on the script-neutral rate first. | Which script does it write English words in, and how much of the "error" is only script? |
| 2.5b | **(exp)** Is the right word among the alternatives? | Why do type-to-fix and the vocabulary depend on this? |
| 2.5c | **(exp)** What share of Hindi errors are vowel length? | |
| 2.6 | **(exp)** Hindi vs English loss at 4-bit | What does quantisation throw away? |
| 2.7 | Read a transducer's output step by step for one utterance | What is the blank symbol for? |

## Stage 3: writing it your way (weeks 5–8)

| # | Rung | Explain |
|---|---|---|
| 3.1 | `feat: schwa deletion rules` **(exp)** against a word list | Why is कमल "kamal" and not "kamala"? |
| 3.2 | `feat: Devanagari to Roman as a weighted transducer` | What is a weight on an arc? |
| 3.3 | `feat: Roman to Devanagari by inverting the transducer` | Why does inversion come free? |
| 3.4 | `test: round trip returns the input` | Which words fail, and why? |
| 3.5 | `feat: per-word script choice with a switching penalty` (Viterbi) | Work a five-word sentence by hand. |
| 3.6 | `feat: learn rule weights from one correction` **(exp)** | How does one fix change other words? |
| 3.7 | `feat: typed number rendering` (lakh, crore, dates, sections) | Which changes are forbidden? |
| 3.8 | `data: Hindi number words 0–99 and their confusable pairs` | Why can उनतीस → उनतालीस change two digits at once? |
| 3.9 | `feat: mod-97 check and two-code read-back` **(exp)** | Why do ordinary check digits miss this? |
| 3.10 | `feat: checks already in Indian life` (PAN, GSTIN, PIN, weekday against date) | Which check would have caught your last wrong number? |

## Stage 4: Shruti v0, the app (weeks 8–11)

| # | Rung | Explain |
|---|---|---|
| 4.1 | Streaming recogniser through sherpa-onnx in a Rust binary | Where is the cache between chunks? |
| 4.2 | `feat: three text states` (tentative, settling, committed) | Why may committed text never change? |
| 4.2b | `feat: measure correction cost` (keystrokes and seconds to repair) | Why is this a better target than error rate? |
| 4.2c | `feat: visible gap for unsure words` | Why does a stenographer write raw sounds and not guess? |
| 4.3 | `feat: vocabulary entries in both scripts` | How does one entry become many? |
| 4.4 | `test: decoy words` **(exp)** | Does "Vinti" damage "twenty"? |
| 4.5 | `feat: safe paste into the focused app` | What can go wrong with the clipboard? |
| 4.6 | LibreOffice dictation | |
| 4.7 | **(exp)** Lattice oracle coverage | Is the right word among the alternatives? |
| 4.7b | `feat: type two letters to fix a word, across scripts` | How does `va` find वार्ष्णेय? |
| 4.7c | **(exp)** Random spot-checks of uncorrected words | Why is an uncorrected word not proof it was right? |
| 4.8 | Five people use it for a week | What did they correct most? |

## Stage 5: speaking (weeks 11–14, no training)

| # | Rung | Explain |
|---|---|---|
| 5.1 | Speak-then-recognise harness | What does a round-trip error measure? |
| 5.2 | Front end: text to sounds, using stages 1 and 3 | Which parts are shared with dictation? |
| 5.3 | Roman Hinglish in front of an existing open Hindi voice **(exp)** | How much did the front end alone gain? |
| 5.4 | `feat: slot-exact read-back` of numbers and dates | How do you check a spoken case number? |
| 5.5 | `feat: entity admission test` | Speak it, hear it, repair it. |
| 5.6 | Read aloud in LibreOffice | |

## Stage 6: your own model (weeks 14–22)

This is where backpropagation is learned properly, on a model small enough to follow by hand.

| # | Rung | Explain |
|---|---|---|
| 6.1 | A two-layer network with gradients written by hand, no framework | Derive one weight's gradient on paper. |
| 6.2 | The same in PyTorch; compare gradients | What does autograd record? |
| 6.3 | CTC forward algorithm on paper for a 3-letter word and 5 frames | Why sum over alignments? |
| 6.4 | `feat: CTC loss from scratch`; compare with the library | Where does the gradient flow through the sum? |
| 6.5 | **(exp)** Shruti Zero: a 5–20M model on about 100 hours, on the Mac | Read the loss curve: what is it learning first? |
| 6.6 | Greedy decode, then beam search | What does the beam keep? |
| 6.7 | `feat: integer CTC scoring` (max-plus first) | Why does max-plus avoid rounding? |
| 6.7b | `feat: score every single swap in one pass` (forward and backward sweeps) | Why are two sweeps enough for all swaps? |
| 6.7c | `test: wrap-around integers give one result in any order`; 7-bit activations | Which x86 instruction saturates, and why does 7 bits make it exact? |
| 6.7d | **(exp)** Detection versus checker size, per akshara and per line | Why does averaging over a line throw the signal away? |
| 6.8 | **(exp)** Same score on Mac and x86 | Which instruction broke it, if it broke? |
| 6.9 | Optimisation exercises: fixed point, SIMD, memory-mapped weights | Each with a before and after. |

## Stage 7: aKriti (weeks 22–34)

Stage 6's CTC model is reused, with line images in place of audio.

| # | Rung | Explain |
|---|---|---|
| 7.1 | **(exp)** Hindi tokenizer tax of three OCR models on 50 court lines | Why does a regex cost four tokens a word? |
| 7.2 | Read-only viewer: page, boxes, hover to block | |
| 7.3 | Build the 60-page set; tally stamps, rotation, scripts | What did the tally surprise you with? |
| 7.4 | **(exp)** Bake-off of open readers, errors by confusable class | Where do they fail together? |
| 7.5 | Kagaz: rotation and script as integer measurements | |
| 7.6 | Line reader: Stage 6's model on line images | What changed besides the input? |
| 7.7 | Kriti's score: check a draft in one pass | Why is checking cheaper than reading? |
| 7.8 | Bindu: candidate list and margin for ि/ी **(exp)** | Why can't a dictionary settle बाद/वाद? |
| 7.9 | Ink counts as an ordered per-stem sequence **(exp)**, on clean and photocopied renders | Why can a plain count not tell ि from ी? |
| 7.9b | **(exp)** The fork: do pixel-only checks reach 60% of the neural check's coverage? | What would that remove from the trusted code? |
| 7.9c | Tag-and-probe on boilerplate **(exp)** | How do you measure a hit rate with no labels? |
| 7.10 | Mohar: ink that is not text | |
| 7.11 | Phoolu: format rules for dates, sections, case numbers | |
| 7.12 | Scorecard and one threshold with a stated error rate **(exp)**, as a sequential test | What does the guarantee not cover? Why may you not peek at a fixed test? |
| 7.12b | Remove one friend at a time **(exp)** | Which friends earn their place? |
| 7.13 | `.akriti` bundle with a Merkle root | Stage 1 returns. |
| 7.14 | Corrections as a hash-chained record | |

## Stage 8: Vinti (a side track from week 9; main build after week 34)

> **Superseded on 2026-11-17.** Vinti is now a pre-processor for courts, in Rust, with no Go and no witness network in the first build. The current rungs are V0 to V9 in the [roadmap](roadmap.md). The table below is kept as history.

| # | Rung | Explain |
|---|---|---|
| 8.1 | **(exp)** Court-data study in Python: does anything beat court × case type? | What is censoring? |
| 8.2 | Effort tiers with a stated error rate **(exp)** | |
| 8.0 | Run `sim/vinti-protocol/run_all.py --quick`; read three attack traces | Which rule closes each attack? |
| 8.3 | Tilted lottery on paper for 3 judges and 10 cases; then run `sim/vinti-allocation` | Why is "exactly 1/n with a cap" impossible? |
| 8.3b | Re-derive the attacker's ceiling of 1+ε | |
| 8.4 | Typed case states and one transition rule, in Rust | Corda's "contract", in your words. |
| 8.5 | Compile the rule to WebAssembly; run it from Go | Why one binary and one hash? |
| 8.6 | A log, and a second "court" whose witness re-runs the rules | Why can a standard witness not stop a double allocation? |
| 8.6b | Quorum and the two thresholds (f+1 and k) | What does each one buy? |
| 8.6c | The log is the record; rebuild the index from it | |
| 8.9 | Pre-check tool: one limitation rule, versioned, with a re-runnable proof | Who gains with no network at all? |
| 8.7 | The ladder: signed → logged → witnessed → anchored | What works with no network? |
| 8.8 | Fabric adapter with two functions | |

---

## Reading list, in order of first use

| For | Read |
|---|---|
| Stage 1 | Unicode Standard chapter 12 (Devanagari); UAX #15 and #29; RFC 8785; RFC 6962 §2 |
| Stage 2 | Jurafsky & Martin, speech chapters; the sherpa-onnx streaming docs |
| Stage 3 | Mohri, "Weighted finite-state transducers in speech recognition" |
| Stage 6 | Karpathy's micrograd lecture; Graves et al. 2006 (CTC); Hannun, "Sequence Modeling with CTC" (Distill) |
| Stage 7 | Angelopoulos et al., "Learn then Test" |
| Stage 8 | The Corda technical white paper; "Certificate Transparency" (RFC 9162); Jecmen et al. on randomised assignment |
