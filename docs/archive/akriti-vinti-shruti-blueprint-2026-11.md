<!-- Tracked copy of LOCAL_DOCS/claude-finalization-2026-11-01/BLUEPRINT.md (2026-11-05). -->

> **2026-11-10:** superseded where it differs by the [master spec](master-spec-2026-11.md), whose §2 lists the corrections. The maths explanations here still stand.
>
> **Status:** research blueprint, 2026-11-05. Planned and unrun: no model, benchmark, allocation result or novelty claim here is established by aKriti/Vinti/Shruti work yet.
>
> **Evidence:** the cited reports live in `LOCAL_DOCS/claude-finalization-2026-11-01/evidence/`, which is git-ignored and local only.
>
> **Ownership:** where this blueprint proposes fine-tuning or distilling from open weights, that depends on the *pending* ownership amendment (§7.2). Until Devansh accepts it, D002 in [the decision log](akriti-decision-log.md) governs.

# Blueprint: aKriti · Vinti · Shruti

**Date:** 5 Nov 2026. **Status:** final research blueprint, nothing to build from yet. You (Devansh) write the code. This document tells you *what* to build, *why* it is shaped this way, and *what result would prove it wrong*.

It supersedes `FINAL-RESEARCH-DIRECTION.md` and `BUILD-PATH-2026-11-05.md` wherever they disagree. The citations are in `evidence/`:

| File | Covers |
|---|---|
| `research-akriti-clever-engineering.md` | 18 aKriti ideas, tokenizer-tax measurements |
| `research-shruti-clever-engineering.md` | 17 Shruti ideas, arithmetic kills |
| `research-vinti-clever-engineering.md` | 15 Vinti ideas, allocation and statistics |
| `redteam-2026-11-05.md` | fact checks, logic holes, `lipi-core` bugs |
| `research-openresearch-tool.md` | alphaXiv tool and four novelty sweeps |
| earlier `research-*.md` | landscape, determinism, triage, DeepSeek infrastructure |

---

## 0. The idea behind all three, in one paragraph

DeepSeek's real advantage is not bigger models. It is **putting expensive computation only where it is needed, and proving cheaply that the rest is fine.** Examples: sparse attention picks the few tokens worth attending to; multi-token prediction accepts several tokens at once; optical compression reads a page cheaply first.

All three projects use the same pattern:

> **anything cheap proposes → a small, exact checker verifies → the expensive model works only on what fails → every decision is logged with a stated error rate.**

- **aKriti:** a PDF text layer or legacy-font remap proposes the text, a tiny integer CTC model checks each line, and the VLM rereads only the lines that fail.
- **Shruti:** a fast streaming pass proposes, confidence picks the uncertain words, and a long-lookahead second pass rereads only those.
- **Vinti:** the lottery proposes allocations, statistics give each one a stated error rate, and the public audit log checks it continuously.

Learn this pattern once and you have the architecture of all three.

---

## 1. Corrections you must know (from the red team)

| Earlier claim | Corrected fact | Consequence |
|---|---|---|
| NCMS model's complexity score uses many factors (parties, documents, value…) | It uses only **number of accused + number of witnesses**. The longer list is a separate sub-committee recommendation on timelines. | The official score needs no VLM. aKriti's value to Vinti must be *proven* by Stage B; it cannot be assumed. |
| DDL data licence unclear | **CC BY-NC-SA 4.0** (non-commercial), anonymised | Fine for research; commercial use needs a separate licence. Party counts/types may not exist as columns. |
| Nemotron streaming Hindi WER 6.8 | 6.8 only at 1.12 s chunks with the language given. **8–11 at dictation latency.** | Use realistic numbers in claims. |
| Nemotron licence conflict | Not real: the weights are **OpenMDW-1.1** | Usable. |
| Nemotron Parse Hindi CER 9.4% | Measured on only 85 pages, NVIDIA GPUs only | Not a laptop baseline. |
| samebit proves cross-device integer models | Real but tiny: one author, an integer *conversion* matching fp32 top-1 only 93%, about 5× slower on CPU | Use it as inspiration only. Stronger evidence: arXiv 2607.23227 (INT8 byte-identical across ARM, names what breaks on x86) and 2610.21300 (deterministic OCR→inference pipeline). |
| VERDICT shows re-render verification is weak | True, but measured on **chemical diagrams**, not text | Indic text OCR is untested; your kill test stays meaningful. |
| DeepSeek-OCR uses 64–100 tokens per page | That was v1. v2 uses 256–1,120 and decodes text, not summaries | Page "skimming" needs a different cheap reader. |
| Text-layer speculative decoding is novel | **Taken.** HSD (arXiv 2602.12957) and GravityOCR use OCR drafts | What remains open is the *integer verifier* as the checker (§2.2). |
| Vinti introduces random allocation | Delhi/Bengaluru commercial courts **already allocate at random** (since 2020), and J-PAL studied them (Rao et al. 2026) | Vinti makes randomness *balanced and verifiable*. This is also a public dataset to test on now. |
| Court queueing models are new | Bakshi, Kim & Randhawa (MSOM 2024) modelled India's Supreme Court as a queue with re-hearings | Cite it, build on it. |

**The determinism hole, and its fix.** The earlier design said that two machines finalise the same record. But if the float VLM proposes different text on each machine, the records differ. The fix changes what "reproducible" means:

> Reproducibility is **not** "every machine produces the same extraction." It is "**given the published extraction, every machine reaches the same verdict on it.**"

The published record (text + integer boxes + reading order) is the claim. Anyone re-runs the integer verifier on the pinned page raster and must get the identical score and accept/reject decision. This is exactly what Vinti needs, because a party checks a claim; it does not need to regenerate one. Three things also need pinning:

- **Reading order:** a canonical integer sort over boxes (written into the spec).
- **Rasterisation:** a pinned PDF renderer and image decoder version; their hashes go in the manifest.
- **The verifier:** one model, identical on every device. Never tier it by device.

---

## 2. aKriti: the evidence engine for Indian documents

### 2.1 One-sentence thesis
Recognising clean printed Hindi is nearly solved. **aKriti makes document extraction *checkable*:** every block has a box, a calibrated error rate, and a verdict any machine can reproduce.

### 2.2 The engine (top 5, built in this order)

**① Role reversal: anyone drafts, a tiny integer model checks.**
- *Normal speculative decoding:* a small model drafts, a big model verifies.
- *aKriti flips it:* drafts come from wherever is cheapest — the PDF text layer, a Kruti Dev remap, a store of court boilerplate, or the VLM. A small CTC model checks each line in **one parallel pass** (milliseconds on a CPU). Generating the same line with a VLM takes many serial steps.
- *Why it works:* CTC computes the probability of a given transcript for a line image in a single forward pass. This is the "forward algorithm" — a dynamic program over all alignments of the text to the image columns. Checking a transcript is therefore far cheaper than generating one.
- *Side effect:* text-layer content that does not match the pixels (hidden or injected text in a filing) gets caught automatically.
- *Novelty:* drafting from the text layer exists (HSD, GravityOCR); **an integer verifier as the checker, combined with a stated error rate, was not found.**
- *Kill test:* on born-digital court PDFs, the share of lines accepted without the VLM is below 50%, or wall-time saving is below 2×.
- *Measure first:* what fraction of filings are born-digital rather than scanned. The gain depends on it.

**② An integer accept threshold with a stated error rate (Learn-then-Test).**
- *Idea:* pick the verifier threshold on held-out, hand-checked blocks so that **among accepted blocks, the error rate is ≤ α with probability ≥ 1−δ**. This is a hypothesis test, not a hope.
- *Determinism:* score and threshold are integers, so every machine makes the same decision.
- *The confidence signal:* the strongest signal is **CTC-vs-VLM disagreement**, because they fail differently (2606.29213). Classical engines miss numerals and look-alike letters; VLMs miss conjuncts, nukta and matras.
- *Traps:*
  - Split calibration by *document*, not by block, because blocks from one filing fail together.
  - Never refit the score on calibration data.
  - Certifying a 1% error rate needs roughly 600 or more checked blocks across many documents.
- *Kill test:* realised error on a fresh test set exceeds α in more than δ of bootstrap resamples.

**③ The akshara grammar, used everywhere.**
- *What:* a small finite-state machine that accepts only valid Devanagari syllables.
- *Where it is used:*
  - It masks decoding at no runtime cost.
  - It shapes the CTC search.
  - It refuses invalid strings before they are hashed.
- *Honest expectation:* it barely lowers CER, because VLM errors are mostly *valid but wrong*. Its value is **clean, canonical hashes** and catching garbage early.
- *Learning value:* this is where you learn automata theory hands-on.

**④ Geometry from ink, all integer.**
- Snap boxes to connected components of ink, with a guard.
- Get word- and akshara-level boxes free from the CTC alignment.
- Bound how long a line's text can be from its ink, which catches the repetition loops VLMs fall into. DeepSeek-OCR produced output up to 71× the reference length on Devanagari.

**⑤ Legacy fonts decoded once per font, not per page.**
- Render each glyph of the embedded font and read it with the CTC model.
- Solve glyph→Unicode as a **substitution cipher**, scored by the akshara grammar and a Hindi n-gram model.
- The decoded font becomes a free, perfect draft for ①.

### 2.3 The tokenizer tax: measure it in week 1
Qwen2.5/3 spend **about 3.8–4.8× more tokens per Hindi word than English**.
- *The cause is the pre-tokenizer regex, not vocabulary size.* The regex treats matras and the virama as non-letters, so BPE can never merge across them. That puts a floor of about 3.3 tokens per word.
- *Qwen3.5 fixed it* with a mark-aware regex (Nepali premium 2.20× vs 4.42×).
- On a laptop, decode time scales with output tokens, so this is the **single biggest speed lever**: about 3.6× decode steps, versus about 1.5× from multi-token prediction.
- *Unmeasured:* PaddleOCR-VL's tokenizer (ERNIE-4.5) and Nemotron Parse's. **Counting them on 50 court lines is your first experiment.** It decides the proposer.

### 2.4 Adopt; don't research
- Speculative decoding and multi-token prediction in OCR.
- olmOCR text-layer prompting.
- GRPO with verifiable OCR rewards.
- Learn-then-Test / conformal risk control (VerifyDoc, GRC).
- Agreement-based confidence.
- Connected-component snapping.
- Kruti Dev detection tables.
- PDF hidden-text checks.
- MatQuant/MatFormer.
- Tokenizer regex repair.
- Content-hash caches and Merkle diffs.

### 2.5 Riskiest assumption
**A legally usable corpus of degraded court filings.**
- Mitigation: start with public judgments and cause lists (born-digital and scanned), then approach a High Court registry.
- The first evaluation set is **60 pages**, not 300. About 1–2 hours per page by hand is realistic.

---

## 3. Vinti: verifiable, balanced case allocation

### 3.1 One-sentence thesis
Courts already assign some cases at random. **Vinti makes allocation *balanced, ungameable and publicly auditable*,** and gives each case an effort estimate with a *guaranteed* error rate. Document features from aKriti are a research add-on that must earn its place.

### 3.2 The engine (top 5)

**① A balanced lottery with uniform marginals (from clinical-trial randomisation).**
- *Rule:* every eligible judge gets each case with probability exactly 1/n.
- *Why it resists gaming:* a case's chance of reaching any particular judge is then **independent of its complexity score**. Inflating the score cannot buy a judge.
- *How balance is kept anyway:* through *correlated* draws.
  1. Each day's batch is shuffled by a public beacon (drand) and dealt round-robin within weight tiers.
  2. Leftover imbalance carries over, under a cap (the "big-stick design" and Berger's maximal procedure from clinical trials).
- *Theory guarantee:* Budish–Che–Kojima–Milgrom 2013 shows a capped, balanced lottery always exists.
- *Publish:* q, the maximum chance any case can land on any one judge (Jecmen et al., peer-review assignment).
- *Kill test:* in simulation on court data, load stays within 10% of the deterministic "least-loaded" rule, and an attacker's success stays ≤ 1.5/n.
- *Rule:* **never let the score define the judge pool.** That would break score-independence and trigger the Venice Commission's warning about specialisation pools.

**② Log each assignment's probability, so the court becomes a running experiment.**
- Because each assignment's probability is known, you can evaluate alternative policies *offline* (inverse-propensity weighting), as in peer review (Saveski et al. 2023).
- It separates *judge effects* from *case effects* causally. That answers the central question: is complexity real effort, or just court process?
- *Usable now:* Delhi/Bengaluru commercial courts (random since 2020) and the J-PAL study.
- *Test:* do case features add ≥ 0.02 C-index **within judge**?

**③ Conformal survival tiers with per-group guarantees.**
- *Output:* "a tier-2 case finishes within X hearings with 90% probability", with the guarantee holding separately for each state × language (Mondrian/multivalid conformal).
- *Why DDL data fits:* censoring is administrative. Every pending case is censored at the known dataset end date, which is exactly what Candès–Lei–Ren's conformal survival method needs.
- *Why courts can accept it:* it is an estimate with a stated error rate, not a deadline. The Supreme Court disfavours fixed trial timelines.
- *Novelty:* not found applied to courts.
- *Kill test:* realised coverage misses the target by more than 2 percentage points in any group.

**④ Audits by betting martingales (election-audit statistics).**
- *Extraction audit:* sample cases by beacon, and a clerk checks each factor against its page box. Count only errors that would flip a tier, so sampling concentrates near tier boundaries. This is a **risk-limiting audit**, as used in US elections.
- *Allocation audit:* anyone can test continuously that allocations and overrides match the declared probabilities. The test stays valid however often you peek (Ville's inequality).
- *Target:* detect steering of 5% of cases within about 6 months.

**⑤ A learned integer scorecard (RiskSLIM/FasterRisk).**
- *What:* additive integer points with caps, monotone, so more of a factor never lowers the score.
- *Inputs:* Delphi weights become *bounds* on the fit, not ground truth.
- *Publishes:* the worst-case gain from gaming any one factor. Court-fee-backed valuation is a costly signal, so it is safe to include.
- *Kill test:* it loses more than 0.01 C-index against a gradient-boosted model.

### 3.3 Trust layer: adopt, don't invent
- **Per-court log:** an RFC 6962 transparency log (Tessera) with SCITT statements (RFC 9943/9942). SCITT uses CBOR, so you need deterministic CBOR alongside JSON.
- **Witness quorum:** k > (n+f)/2, e.g. 5 of 7 courts tolerating 2 colluders. Witnesses need **Merkle consistency proofs**, not just inclusion proofs.
- **Salted commitments:** low-entropy hashes such as case numbers are open to dictionary attacks.
- **Randomness:** drand behind a pre-committed pool.
- **Verification:** deterministic re-execution with reproducible builds, not zk-proofs.
- **Storage:** SQLite per case (blobs under 100 KB inline), with 3FS lessons (version numbers on messages, self-fencing, hash-diff anti-entropy).
- **What the log records:** every category or marker edit, every recompute and every override, each as its own event. The Registry already changes categories silently.

### 3.4 Kill tests, in order
- **Stage A0 (public, now):** Delhi/Bengaluru commercial-court random allocation data.
  - Does the balanced lottery beat the current practice on load spread?
  - Do metadata features add within-judge signal?
- **Stage A (DDL, research licence):**
  - Baseline: court × case type × filing year + court type + filing-to-first-hearing lag.
  - Add act/section markers (IBC, GST, NDPS, POCSO, bail, custody).
  - Kill if the gain is < 0.02 C-index **within court**.
- **Stage B (partner):** aKriti-extracted features from real filings. This is the only stage that tests the aKriti→Vinti link.

### 3.5 Riskiest assumption and wedge
- **Riskiest assumption:** that document features add within-court signal, *and* that a partner will share filings.
- **Mitigation:** Vinti's allocation engine (①②④) is valuable **without aKriti**. Ship it first.
- **Wedge:** arbitration institutions. *CORE v. ECI SPIC* (2024 INSC 857) struck down one-sided arbitrator appointment; a verifiable neutral appointment log fits it directly. Commercial use cannot rely on DDL data.

---

## 4. Shruti: speech that writes Hindi the way *you* write it

### 4.1 One-sentence thesis
Good open Hindi ASR now exists. **Shruti owns what happens after recognition:** per-word script choice learned from *your* corrections, names that work in both scripts, and a private transcript lattice stored instead of audio.

### 4.2 The engine (top 5)

**① The renderer as a weighted transducer with a per-user profile.**
- Your Roman-spelling habits are rule weights, smoothed toward global defaults and learned from your corrections.
- **One fix generalises:** correcting "kamala"→"kamal" teaches "drop the final schwa", so every similar word changes.
- A two-state Viterbi pass with a switching penalty picks Devanagari or Roman per word. This also stops streamed text flickering between scripts.
- **Schwa deletion is needed from day one,** because Devanagari→Roman requires it (Arora 2020, about 98%). The same module later becomes the TTS front end.

**② One vocabulary entry for both scripts.**
- Run the renderer *backwards* to expand one entry into all its script and spelling variants under one ID.
- Feed those variants to the existing trie biasing (sherpa-onnx hotwords, NeMo boosting). Adopt that, don't build it.

**③ A free second pass from one model.**
- Nemotron's weights support both short lookahead (80 ms, WER about 8.1) and long (1.12 s, about 6.8).
- Stream with the short lookahead, then re-decode only low-confidence spans with the long one, from a saved encoder state of about 6 MB.
- *Unverified:* whether the lookahead can switch mid-stream while reusing the cache. Test that first.

**④ A lattice instead of audio, sized and attacked.**
- *Size:* a pruned word-alternatives list with timings is about 2 KB/min, against about 120 KB/min for compressed audio.
- *Privacy test:* train a speaker-ID attacker on transcript, lattice and raw posteriors. The lattice passes only if it leaks no more than 5 points above transcript-only.
- *Novelty:* nobody has attacked lattices before; this is open.
- *Reuse:* the same object feeds corrections, the LLM in speech-to-speech (n-best beats 1-best), and RL data.

**⑤ Shruti Tiny trained by GRPO, with teacher transcripts as the reward reference.**
- *Reward:* scored after rendering with a script-agnostic metric (OIWER/SN-WER).
- *Evidence:* arXiv 2610.32572 finds supervised fine-tuning copies nearly all teacher errors, while GRPO passes on about 27%.
- *Novelty:* no one has used a script-agnostic reward in ASR RL yet.

**Killed by arithmetic** (a good lesson in checking before building):
- *MLA-style cache compression:* the streaming cache is about 6 MB, around 1% of the int4 weights, so there is nothing to win.
- *Hashed personal memory instead of a trie:* Aho–Corasick is already constant time per step.

### 4.3 Adopt
- **Biasing:** NeMo / sherpa-onnx.
- **Quantisation and speed:** int4 k-quant, TDT frame skipping.
- **Text normalisation and turn-taking:** WFST inverse text normalisation for Hindi numbers and dates, end-of-utterance tokens / Smart Turn.
- **Evaluation:** SN-WER/OIWER.
- **Cascade speech-to-speech:** pass n-best lists to the LLM.

### 4.4 Riskiest assumption
**Per-word script control is a real advantage over Nemotron/udgam + IndicXlit**, and Nemotron's Hinglish quality (unmeasured) is good enough.
- *Cheapest kill:* simulated-user tests of the renderer on Dakshina data, all on the Mac.
- udgam is releasing a model almost every week, so a **2-week demo** is worth doing early (see §6).

---

## 5. The shared core (`lipi-core`, which you write)

It holds what all three need and no vendor ships:
- akshara grammar (an FSA, not ad-hoc code)
- NFC with a **pinned Unicode version**
- Devanagari↔Roman transducer
- canonical JSON (RFC 8785 subset) + deterministic CBOR
- RFC 6962 Merkle with inclusion **and consistency** proofs
- salted commitments
- integer CTC forward scoring

My draft is an answer key with **known bugs**. Each one is a lesson; try to find them yourself before reading `redteam-2026-11-05.md` §3:
1. A stray matra after a space, digit or danda is absorbed into the previous grapheme and never flagged.
2. The Vedic Extensions (U+1CD0–1CFF) and Devanagari Extended (U+A8E0–A8FF) blocks are unclassified.
3. The old eyelash-ra order `र ZWJ ्` is mis-split.
4. Wrong mark order and double matras are accepted.
5. Integers above 2⁵³ diverge from RFC 8785.
6. Duplicate JSON keys are silently dropped by the parser.
7. The Python cross-check sorts non-BMP keys differently from JCS.
8. No consistency proofs.
9. Proofs are O(n) and panic on a bad index.

*Programming lesson in this list:* your spec (the grammar) and your tests should come from Unicode's own data (UAX #29, Indic syllabic categories), not from examples you invented.

---

## 6. Order of work (realistic, learning-first)

| When | What (you build) | What you learn | Visible artifact |
|---|---|---|---|
| Weeks 1–3 | `lipi-core` from scratch: akshara FSA from Unicode data, canonical JSON, Merkle + consistency proofs. Fix the 9 known bugs as test cases. | Unicode, automata, hashing, Rust | crate + post "Why Hindi breaks hashing" |
| Week 2 (side) | **Tokenizer tax measurement:** ERNIE-4.5, Nemotron Parse, Qwen3.5 on 50 court lines | Tokenizers, BPE internals | short post with numbers (nobody has published these) |
| Weeks 4–8 | aKriti bake-off on **60** hand-checked court pages (PaddleOCR-VL, Surya, Chandra, Qwen3.5-VL). Measure born-digital share. | Evaluation design, OCR error taxonomy | first Indic court-page benchmark |
| Weeks 6–7 (parallel) | **Shruti 2-week demo:** Nemotron + your renderer + schwa module, on the Mac | Streaming ASR, WFSTs | demo video (beats udgam on script control or doesn't) |
| Weeks 9–14 | Vinti Stage A0: balanced lottery simulation + within-judge test on Delhi/Bengaluru commercial-court data; conformal tiers on DDL | Survival analysis, conformal prediction, randomisation | preprint |
| Weeks 15–28 | aKriti engine ①②: train the integer CTC verifier on the Mac; Learn-then-Test threshold; cross-ISA test (ARM Mac vs x86) | CTC, quantisation, risk control | "checkable extraction" demo |
| Weeks 29+ | Vinti log + witnesses; aKriti ③–⑤; Shruti ④⑤; Stage B partner outreach | Transparency logs, RL | papers, pilots |

Each row produces something public. That matters for both community attention and a lab job.

---

## 7. Decisions still yours
1. Shruti's public name (udgamlabs/shruti collision).
2. Ownership amendment: permissive bases and teachers allowed, with a licence check per artifact (needed by all three).
3. Whether to delete or keep my `crates/lipi-core` draft as an answer key.
4. Cloud GPU budget for weeks 15+.
5. Which institution to approach first: a High Court registry or an arbitration centre.

## 8. Research tooling
Use **alphaXiv / OpenResearch `orx discover`** as one of four sources for novelty checks and for a weekly new-paper feed. Turn telemetry off with `orx telemetry off`. "Not found on alphaXiv" ≠ novel: it missed HSD, which a plain web search found at once.

## 9. Ideas to watch
**Looped / elastic-depth models: NVIDIA Nemotron-Labs Dory 1.0 (Oct 2026).**
- *What it is:* a 4B text-only LLM, English plus code, OpenMDW-1.1.
  - Structure: 8 input layers, then a shared 20-layer block looped 1–4 times, then 8 output layers.
  - One checkpoint serves several compute budgets.
  - KV cache is kept for the last loop only, so memory does not grow with the loop count.
  - Biggest gain is from 1→2 loops.
- *Not usable directly:* no vision, no audio, no Hindi.
- *Prior art for the technique:* Universal Transformers (2018), Huginn recurrent depth (2025), Ouro/LoopLM, Mixture-of-Recursions.
- *Why it matters:* it is the blueprint's core pattern ("spend compute only where needed") applied to **depth**. It is an alternative to Matryoshka **width** tiers.

Where it could fit:
- **Shruti Tiny:** a looped encoder block.
  - The phone runs 1 loop and the laptop runs 2–4, from one set of weights.
  - The second pass (§4.2 ③) can become "re-run uncertain spans with more loops" — the same model, more thinking, only where needed.
  - Kill test: at matched parameter count, 2-loop WER ≤ a 2× wider non-looped model.
- **aKriti proposer:** the VLM may be looped. The **verifier may not**: its loop count is fixed and recorded in the manifest, or hashes stop matching across devices.
- **Dev tooling:** a capable local model with a permissive licence for coding and agent work. llama.cpp support currently needs PR #30306.
