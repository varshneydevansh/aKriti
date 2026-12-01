# Shruti

**One page. Updated 2026-12-01. Open Source (Apache-2.0).** Detail: [master spec](../master-spec-2026-11.md) §4, Shruti repo `docs/BLUEPRINT_2026_11.md` §9. Characters: Shruti repo `docs/BRAND_AND_FRIENDS.md`.

## What it is
Shruti is an **open-source (Apache-2.0), multi-tier speech foundation family (STT, TTS, and native full-duplex Speech-to-Speech)** for Hindi, English, Hinglish, and all 22 scheduled Indian languages—spanning low-latency edge devices up to large compute servers. Its consumer product is **Bolio**.

## How Shruti Stands Out in a Crowded Voice Landscape

1. **Unified Audio Bus + Native Full-Duplex at 7.5 Hz:** One canonical **24 kHz mono PCM** audio bus runs **PBFDAF FFT echo cancellation (<2 ms CPU)** at the front door before branching into Lane 2A (deterministic dictation) or Lane 2B (full-duplex). (16 kHz mono is permitted only on low-bandwidth STT-only edge paths.) Lane 2B adopts the `Haru-4B` architecture recipe (**7.5 Hz continuous 24 kHz audio latents + 1-step MeanFlow MLP head**, ~65 ms Apple Silicon latency class)—gated behind a **1-day Indic codec probe** testing Hindi retroflexes, aspirates, and nasalization before Lane 2B training.
2. **System-One Speech Decisions (`DuplexJev` Pattern, Apache-2.0 Clean):** Instead of transcribing audio to text before making turn-taking or routing decisions, Shruti pairs a frozen `Qwen3-ASR-0.6B` encoder with our own Apache-2.0 2-frame stacked MLP connector (`6.5 tok/s`) to read N typed decisions in **one forward pass** (`0 decode steps`, ~92 ms for 10 decisions, 21× faster than ASR→LLM). **License & Courtroom Hygiene:** We never use `DuplexJev`'s CC BY-NC `-Para`/`-Emotion` weights (derived from ESD); we train our own Apache-2.0 connector strictly on turn-taking/backchannel/routing labels without emotion profiling.
3. **Dual-Brain Foreground/Background Execution (Qwen-Audio-3.1-Live + RightNowAI `duplex-v0` + Sophon-Realtime Live Mode):** **Shruti** runs the foreground voice loop—using **4-way single-token turn detection** (`finished / still-talking / backchannel / thinking`), **speculative silent starts** (withdrawn unheard if the speaker resumes), **240 ms barge-in with exact history truncation**, and **1.2 s spoken lead-ins** (*"Ek second, check karta hoon..."*)—while **Kriti / Vinti / DOKEY** runs slow reasoning, document lookup, and tool calls concurrently in the background via `delegation.created` → `commentary.append` / `thinking.append`.
   - *Hardened Runtime Invariants:* (a) **Strict read-only barrier** during speculative silent starts (zero mutating tool calls until `committed`); (b) **Barge-in history truncation** at the exact spoken word/timestamp; (c) **LoRA-safe LCP prefix KV-cache** (per-user cache on Bolio; upper-layer LoRA or trie biasing on multi-user Vinti servers); (d) **Pre-TTS text normalization** (strip Markdown, URLs, and raw symbols before speaking); (e) **Gated build order** (lock `lipi-core` contracts and prove Lane 2A dictation before activating Lane 2B full-duplex); (f) **Vinti Courtroom Compliance Gate** (hard config/compile gate disabling emotion/paralinguistic profiling inside courtrooms).
4. **15-Minute Personal-Voice & Courtroom Adapters:** Adapt a compact ~0.6B Indic/Hinglish streaming ASR model on 10–20 minutes of one speaker's natural voice via a tiny (~15–30 MB) personal LoRA—shipped as a 1-click free Colab GPU recipe for **Bolio** users and a per-judge / per-steno courtroom adapter for **Vinti** (zero daily courtroom audio leaves the building).
5. **Zero-Shot Voice Conditioning:** A 3-second to 3-minute clean reference clip sets speaker voice and style (with explicit consent and ownership rules).
6. **Per-Word Hinglish Script & Correction-Cost Optimization:** Writes each word in your preferred Devanagari/Roman mix, supports cross-script type-to-fix (`va` → वार्ष्णेय), and optimizes for minimum user repair time.
7. **Two-Code Indian Number & Legal Read-Back:** Reads critical numbers in both Hindi words and English digits so confusable pairs (`29` उनतीस vs `39` उनतालीस) cannot slip through in DOKEY or Vinti court orders.

## Open-Weights, Ownership & Attribution Policy (Updated 2026-12-01)
Permissive open weights (Apache-2.0, MIT, OpenMDW-1.1—such as `higurashi-ai/Haru-4B`, `Qwen3-ASR-0.6B`, `Nemotron-3.5-ASR-Streaming`) and open preprocessing tools (`FastDialogueSidon`) are permitted as declared starting material behind `ShrutiTranscript` and our runtime interfaces (superseding the old `arch-0014` / `lipi` ADR-0004 ban). **Zero vendor lock-in:** we fuse the minimal math/systems ideas into our own clean Rust + PyTorch codebase, attribute every upstream paper/project in `CREDITS.md` / `NOTICE`, and lock exact checkpoints only after benchmark measurement.

## Compute Tiers (3 Standardized Tiers)

| Tier | Target Hardware | Capabilities |
|---|---|---|
| **Edge / Small** | Phones, browser/WASM, LibreOffice, DOKEY voice onboarding | Low-latency streaming STT + narrow-grammar field filling + compact 24 kHz TTS |
| **Balanced / Desktop** | Apple Silicon Mac (Bolio desktop), mid-range laptops | Streaming Hinglish STT + per-word script renderer + 15-min personal LoRA + distilled 0.5B–1B 7.5 Hz full-duplex |
| **Accurate / Server** | Workstations, Vinti court servers | High-accuracy Indic/Hinglish STT + Haru-4B-class Indic fine-tuned native full-duplex S2S & voice conditioning |

## ΔX Engineering Levers (Updated 2026-12-02)

- **Unified Local Backbone Candidate (`Gemma 4 E2B/E4B/12B` vs `Qwen3.5-4B`):** With `Qwen4-Max` API-only, **Gemma 4 (`E2B`/`E4B`/`12B`, Apache-2.0)** is the primary unified VLM+Audio candidate (native audio + vision on `E2B`/`E4B`/`12B`; encoder-free unified `12B` runs in 16 GB unified memory). Run a 1-day Hindi/Hinglish token-fertility and ASR bake-off against `Qwen3.5-4B` (`Haru-4B`) before locking the local tokenizer, keeping `lipi-core` strictly UTF-8 model-agnostic.
- **Our Own System-One Jev Head (`0 Decode Steps`, Apache-2.0 Clean):** Generalize the `DuplexJev` single-forward-pass pattern into our own Apache-2.0 decision head across **both** Shruti (turn-taking, barge-in, script-switch, Kriti routing—zero ESD emotion data) and aKriti (page triage + Voice-to-Mask target selection).
- **NVIDIA AutoFA Eval Harness & Plato's Key Warm-Starts:** Use [NVIDIA AutoFA](https://github.com/NVIDIA/AutoFA) (Apache-2.0 code) to mine failed Hinglish/court eval rollouts into reusable Python regression detectors. Treat Stanford Hazy Research's closed-form orthogonal rotation (*Plato's Key*) strictly as a cheap warm-start diagnostic for mid-layer encoder alignment—never shipped raw in production.
- **10KILOMIND Memory-Bandwidth Levers (Nov 2026):** Apply **8-bit per-head KV cache** (4× less KV traffic), **precomputed system-prompt KV cache** for zero-lag start, and **vocabulary output-head pruning** (~39% fewer output-layer reads on edge devices).
- **PBFDAF Echo Cancellation (<2 ms CPU):** Partitioned-block frequency-domain adaptive filtering before the audio encoder so speakerphone playback never triggers false barge-ins.

## R&D Backlog (Deferred — Post-v1)
Explicitly parked until Lane 2A dictation + personal LoRA ships and passes real Hinglish benchmarks:
- **Surgical Mixed-Precision Ternary / BITCOS Packing:** Extreme 1.58-bit x86/Apple Silicon weight packing over 7.5 Hz MeanFlow.
- **Cartesia H-Net Byte/Audio Dynamic Chunking:** Tokenizer-free Indic chunking research track alongside Unicode aksharas.
- **e-means Codebook Clustering & Inkling Looped Depth:** Compact speech/speaker codebook training and looped-encoder browser models.

## Voice & TTS Measurement Targets
- **Accurate voice first; small voice later** (~5M–18M parameter edge target; time to first sound 80–120 ms on one CPU thread, verified by listening tests and ASR round-trip error rate).
- **Inside courts:** speech is a feature of Vinti (not branded Shruti), and emotion/paralinguistic profiling is strictly prohibited.

## Beside other small Hindi models (read 2026-11-17)

| Model | Size | Hindi word errors per 100 | Notes |
|---|---|---|---|
| Udgam Labs' "Shruti" | 29.5 MB | about 20; 35 on Hinglish | Same name as ours. Tuned from another lab's weights. Keeps 69% of English words in Latin letters. Runs a second or two behind |
| Adalat AI's Koyal | about 0.5 GB | about 11 to 12 | Made for court dictation. Writes digits and punctuation directly. Not trained for mixed speech (58 on Hinglish) |
| Sarvam Edge | about 294 MB | not published | Closed |

All figures are the makers' own or Udgam's tests. None is ours.

**What nobody has yet, at small size:** Hinglish in mixed script, digits and punctuation written directly, court words and names, and the same output on every machine. Those are our targets.

**Where we will trail:** at 30 MB a model built from nothing will be behind one tuned from another lab's weights, and general Hindi accuracy belongs to models 20 times larger.

**Recipe ideas we can use, with no outside model:**
- The open speech sets already mark which words are English, by hand. Those marks give per-word script targets.
- Train at low precision from the start, and test the file that ships.
- Train on written-form text, so digits and punctuation come out directly.
- Clips of silence in training, plus a loudness gate, so nothing is invented in silence.
- A word list beside the model. In one transliterator it added about 10 points for Hindi.
- Favoured phrases at decoding time. Your corrections and a court's word list go there.
- A decoder that cannot loop. Udgam's repeats itself on 1.2% of clips.

**More ideas noted on 2026-11-22, all usable with no outside model:**
- When a new sound or letter is added, start its numbers by hand from the nearest known ones in our own model, then train briefly. One Sanskrit voice was made this way by changing 0.2% of a model.
- Do not trust a home-made score alone. That same voice scored 1.00 on its maker's test while a listener still heard it wrong.
- Our own larger model, fed clean audio, can teach our own smaller model fed noisy audio with a second voice in the room.
- A tiny scorer for the fix step: one 1.9-million-parameter model fixes few typos but is right in 94% of the fixes it makes.
- Measure how much each part of a model suffers at fewer bits, then spend bits under a budget. This is constitution Art. 28 as a tool.
- Timing labels must come from our own model. The small voices we studied (tiny-voca, Alpa) take theirs from an outside aligner, and tiny-voca's audio is made by another model, so their route is closed to us.

**What Bolio is judged against (read 2026-11-22):** FluidVoice and Hex. FluidVoice's best model is tuned from NVIDIA's Parakeet, covers 25 European languages and has no Hindi. Hex is a Rust app that runs other people's models. They win on breadth. Bolio can win with one user: a person who speaks Hinglish, wants each word in their own script, and must not get a number wrong.

**Distilled UX & Engineering Lessons (Nov 2026 Studies):**
- **Honest UI insertion:** Report "Inserted" only when text actually arrived in the target app; otherwise report "Copied". Always put "Hear it first" beside "Download".
- **Two-Zone Determinism:** Neural 8-bit/4-bit engines can diverge slightly across x86 vs ARM rounding; therefore neural outputs live in Zone 2 and are normalized/hashed before entering `lipi-core` Zone 1 receipts.
- **Targeted Second-Pass Decoding:** Decode quickly and run harder search only on low-confidence spans or spans flagged by Indian validators (PAN/GSTIN/PIN/dates).
- **Blockwise Hadamard Quantization (TurboQuant pattern):** Spread activation outliers with sign-flip + Hadamard transforms before low-bit rounding.

**The name:** three products already use "Shruti" for speech: two government court tools and Udgam's model. Shruti stays the project's name. Its public product name is still open.

## Beside ElevenLabs and Sarvam
- **ElevenLabs** (Eleven v4, September 2026) and **Sarvam** (22 Indian languages) both run in their own cloud. On a Hindi test board their best hearing models score about 3.7% to 5.5% word error. Ours will be behind that at first.
- **What Shruti has that they lack:** it runs on your own machine, it writes each word in your script, it is built for cheap fixing, and its numbers are read back in two codes. A checker for gender and respect forms in Hindi is planned first, because their dubbing has no control for it.

## Languages
Changed 2026-11-23 (Devansh): the other Indian languages are worked on alongside Hindi, English and Hinglish, not after them.

How, without losing accuracy (Claude's calls):
- **Built for every Indian script from day one.** Akshara segmentation is generated directly from **Unicode Indic Syllabic Category (`Indic_Syllabic_Category`) + UAX #29** tables across all 22 scheduled Indian scripts (not limited to 9 scripts). The model design does not assume Hindi.
- **Hindi, English and Hinglish are still the first to ship,** because Devansh can judge them himself.
- **A language is called supported only when two things exist:** a test set, and a named person who reads that language and has checked the errors.
- **The order comes from a count** (S1.11): open hours where a person wrote the text, and who we know that can check it. Marathi and Nepali share Hindi's script, so they are the cheapest to try.
- **One experiment early** (S6.12): add a second language to the small model and measure what Hindi loses and what the new language gains.
- **Mixing with English is its own work in each language.** Tamil with English is not Hinglish.

**Where the data is** (counted on 2026-11-11; report `shruti-data-per-language.md` in the evidence folder):
- About 20,200 hours of open speech with text written by people, across the 22 scheduled languages. 20 of the 22 have 300 hours or more. Main sources: IndicVoices, SPRING-INX, Vaani, Kathbath, Common Voice.
- Suggested order after Hindi and English: Marathi, Bengali, Tamil, Telugu, then the rest by which reader turns up first.
- More, later: about 29,000 hours of Vaani audio with no text, which our own model may label. RESPIN's 10,400 hours (Bhojpuri, Magahi, Chhattisgarhi and more) wait on a licence behind a request form.
- Our own: people read given sentences into a page. This is the only route for a language with almost nothing, such as Braj.
- Users' speech is never taken. A user may choose to give a clip and its corrected text.

**How a language is checked:**
- A test set from outside the training sources (FLEURS, the Vaani benchmark, Kathbath's test part). A slice of the training source flatters the model.
- A named reader, using the checking page (S1.12). Places to ask: LibreOffice's Indian-language teams, Common Voice and Wikimedia language groups, students from other states.
- Checks that need no reader: every output is well-formed aksharas; for read speech, the sentence that was read is known.

## Status
Architecture finalized (2026-12-01). Open-weight policy resolved (`lipi` Art. 20). Shared core has started in `lipi`; Shruti Lane 2A build follows aKriti VLM foundation.
