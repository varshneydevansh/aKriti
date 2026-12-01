# Shruti

**One page. Updated 2026-11-30.** Detail: [master spec](../master-spec-2026-11.md) §4, Shruti repo `docs/BLUEPRINT_2026_11.md` §9. Characters: Shruti repo `docs/BRAND_AND_FRIENDS.md`.

## What it is
Shruti is a **multi-tier speech foundation family (STT, TTS, and native full-duplex Speech-to-Speech)** for Hindi, English, Hinglish, and Indian languages—spanning low-latency edge devices up to large compute servers. Its consumer product is **Bolio**.

## How Shruti Stands Out in a Crowded Voice Landscape

1. **Native Full-Duplex at 7.5 Hz (Haru-4B Architecture Recipe):** Instead of slow 1-second STT→LLM→TTS cascades or 8-step discrete RVQ loops, Shruti's bidirectional tier adopts **7.5 Hz continuous 24 kHz audio latents + a 1-step MeanFlow MLP head** with element-wise summed user-audio, model-audio, and text streams (3× shorter context, ~65 ms Apple Silicon latency class, natural barge-in and backchannels).
2. **Dual-Brain Foreground/Background Execution (Qwen-Audio-3.1-Live + RightNowAI `duplex-v0` + Sophon-Realtime Live Mode, Built Open):** Combine the concurrent two-speed split with [RightNowAI/duplex-v0](https://huggingface.co/RightNowAI/duplex-v0) and [Sophon-Realtime](https://github.com/adventists-ai/sophon-realtime) (Apache-2.0) turn-taking mechanics: **Shruti** runs the foreground voice loop—using **4-way single-token turn detection** (`finished / still-talking / backchannel / thinking`, as in DuplexJev/Sophon), **speculative silent starts** (withdrawn unheard if the speaker resumes), **240 ms barge-in with exact history truncation** (keeping only the portion the user actually heard), and **1.2 s spoken lead-ins** (*"Ek second, check karta hoon..."*)—while **Kriti / Vinti / DOKEY** runs slow reasoning, document lookup, and tool calls concurrently in the background via *Client Mode* (`delegation.created` → `commentary.append` / `thinking.append`) or *Responses Mode*.
   - *Hardened Runtime Invariants (Added 2026-12-01):* (a) **Strict read-only barrier** during speculative silent starts (KV prefill and draft text allowed; zero mutating tool calls until `committed`); (b) **Barge-in history truncation** at the exact spoken word/timestamp; (c) **LoRA-safe LCP prefix KV-cache** (per-user cache on Bolio; upper-layer LoRA or trie biasing on multi-user Vinti servers so shared prefixes stay valid); (d) **Pre-TTS text normalization** (strip Markdown, URLs, and raw symbols before speaking); (e) **Gated build order** (lock `lipi-core` contracts and prove Lane 2A dictation before activating Lane 2B full-duplex). Note: Sophon-Realtime's own 4B vs 32B benchmark (VoiceBench 62.4 vs 82.8, Big Bench Audio 44.3% vs 81.8%, and 4B cannot tool-call reliably) confirms why our dual-brain split delegates reasoning/tools to Kriti rather than asking a 4B voice model to reason alone.
3. **15-Minute Personal-Voice & Courtroom Adapters:** Adapt a compact ~0.6B Indic/Hinglish streaming ASR model on 10–20 minutes of one speaker's natural voice via a tiny (~15–30 MB) personal LoRA—shipped as a 1-click free Colab GPU recipe for **Bolio** users and a per-judge / per-steno courtroom adapter for **Vinti** (so zero daily courtroom audio leaves the building).
4. **Zero-Shot Voice Conditioning:** A 3-second to 3-minute clean reference clip sets speaker voice and style, enabling personalized voice replication (with explicit consent and ownership rules).
5. **Per-Word Hinglish Script & Correction-Cost Optimization:** Writes each word in your preferred Devanagari/Roman mix, supports cross-script type-to-fix (`va` → वार्ष्णेय), and optimizes for minimum user repair time.
6. **Two-Code Indian Number & Legal Read-Back:** Reads critical numbers in both Hindi words and English digits so confusable pairs (`29` उनतीस vs `39` उनतालीस) cannot slip through in DOKEY or Vinti court orders.

## Open-Weights, Ownership & Attribution Policy (Updated 2026-12-01)
Permissive open weights (Apache-2.0, MIT, OpenMDW-1.1—such as `higurashi-ai/Haru-4B` for bidirectional speech or top open streaming encoders) and open preprocessing tools (such as `Sidon` / `FastDialogueSidon` for turning single-channel Indic recordings into aligned 2-channel duplex pairs) are permitted as declared starting material behind `ShrutiTranscript` and our runtime interfaces. **Zero vendor lock-in:** we fuse the minimal math/systems ideas into our own clean Rust + PyTorch codebase, attribute every upstream paper/project in `CREDITS.md` / `NOTICE`, and lock exact checkpoints only after benchmark measurement.

## Compute Tiers (Low-Latency Edge to Large Compute)

| Tier | Target Hardware | Capabilities |
|---|---|---|
| **Zero / Tiny (Edge)** | Phones, browser/WASM, LibreOffice, DOKEY voice onboarding | Low-latency streaming STT + narrow-grammar field filling + compact 24 kHz TTS |
| **Small / Balanced** | Apple Silicon Mac (Bolio desktop), mid-range laptops | Streaming Hinglish STT + per-word script renderer + distilled 0.5B–1B 7.5 Hz full-duplex |
| **Core / Accurate** | Workstations, Vinti court servers | High-accuracy Indic/Hinglish STT + Haru-4B-class Indic fine-tuned native full-duplex S2S & voice conditioning |

## ΔX Engineering Lever (Updated 2026-11-30)

- **Surgical Mixed-Precision Ternary/INT4 Packing Over 7.5 Hz MeanFlow:** Keep the 64-dim MeanFlow audio head and embeddings at FP16/INT8 while packing the transformer backbone down to 1.58–4 bits with blockwise Hadamard outlier stabilization (the PinGrid/BITCOS pattern, which compresses Haru-4B from 10.54 GB to ~3.80 GiB on Apple Silicon).
- **10KILOMIND Memory-Bandwidth Levers (Nov 2026):** Apply RAM-bandwidth optimizations to edge Shruti deployments: **8-bit per-head KV cache** (4× less KV traffic at ~0.03 ppl cost), **precomputed system-prompt KV cache** for zero-lag session start, and **vocabulary output-head pruning** (cutting ~39% of output-layer reads by keeping only Indic/English + control tokens on edge devices).
- **Cartesia H-Net Byte-Level Dynamic Chunking (Oct 2026):** Supersedes the earlier Nov 23 skepticism below: Cartesia's 2-stage byte H-Net (3.67B) matched an 11T-token BPE model in ~1T tokens (>10× efficiency), with **Hindi as the #1 compression win over BPE**, and extends to audio chunking—making learned dynamic chunking a live future research track alongside aksharas.
- **Classical Math Deltas:**
  - *Partitioned-Block Frequency-Domain Adaptive Filtering (PBFDAF):* Run a <2 ms CPU FFT echo canceller before the 7.5 Hz audio encoder so speakerphone echo never triggers false barge-ins.
  - *e-means Codebook Clustering:* Train compact speech/speaker codebooks 10× faster via Meta FAIR's `e-means` with dead-cluster revival.
- **Shared Qwen3.5-4B Backbone Family with aKriti:** Haru-4B (Shruti full-duplex speech) and Xiaomi-Lens-0 (aKriti pixel grounding + visual reasoning) both derive from Apache-2.0 `Qwen3.5-4B`, enabling shared base weights with swappable adapters and dual-speed foreground-voice + background-Kriti execution.

## Two tiers (from Devansh's ruling of 2026-11-16)
Accuracy comes before size. Devansh's ruling: people who dictate care more about the right word than about memory.

| Tier | Where it runs | What matters most |
|---|---|---|
| **Accurate** | Vinti, courts, the Mac app | Getting it right. Its size is set by measurement |
| **Small** | LibreOffice, Collabora Office, a phone | Fitting and being fast. Some mistakes are acceptable |

Both tiers use one Rust runtime and one front end. For each model we plot how accuracy falls as it shrinks and pick the point just before it drops. The 20-million-weight size in decision arch-0014 is a starting point for the small tier, not a limit on the accurate one.

## The voice (updated 2026-11-17)
- **The accurate voice comes first.** Its size is whatever a listening test and a recogniser's error rate say it needs.
- **The small voice: about 5 million parameters**, with no separate sound-wave model. A published open model, tiny-voca, does two English voices at 4.5 million and runs about 70 times faster than real time on a processor. It mishears some words. We take it as proof that a model can be made that small, and as a shape to learn from. No code or weights are taken.
- **Trained on real open recordings**, not on audio made by another model. One Hindi set, Rasa, has 50.8 hours under an open licence. Audio made by an outside model would be borrowed weights by another road, which decision arch-0014 rules out.
- **Timing comes from our own hearing model**, so the hearing model is built first and the voice second.
- **A middle size:** 9 to 18 million parameters with our own sound-wave model, if the small one sounds buzzy or misreads words in a listening test.
- **Estimated cost of one training run for the small voice:** 6 to 8 hours on one rented graphics card. Not measured.
- **Where training can run:** rented by the second on Hugging Face Jobs (read 2026-11-17: an L4 card at $0.80 an hour, an A10G at $1.00, an L40S at $1.80, an A100 at $2.50). A job stops after 30 minutes unless a longer limit is set. It is a training tool that never ships, and only open recordings go there. No account or spend exists yet.
- **How we measure it:** time to first sound, speed, peak memory and a speech recogniser's error rate, on one processor thread, with every audio sample published. A public benchmark of 14 small voices (Eren Golge, 11 November 2026) does this and shows model cards often overstate speed. The bar from that test: first sound in about 80 to 120 ms.
- **No reading of emotion from a voice** inside courts. That would be profiling a person.
- **Inside courts** speech is a feature of Vinti, not shown under the name Shruti.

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

**Read on 2026-11-23** (report: `LOCAL_DOCS/claude-finalization-2026-11-01/evidence/`, the two studies dated 2026-11-23):
- **Voice Studio** is a free app with six voice jobs and no model of its own. Its voice uses borrowed weights under a non-commercial licence, and its dictation is Whisper Tiny. Two things to copy: say "Inserted" only when the text truly arrived, otherwise "Copied"; and put "hear it first" beside "Download".
- **Dessa** (Block, October 2026) is a speech-to-speech research preview: it listens and speaks at once. It is waitlist only, with no numbers, and it cannot type. Before Shruti's conversation stage is designed, decide whether it listens while it speaks.
- **Aksharas stay the output unit.** H-Net learns where to cut bytes into chunks. It wins only at about a billion weights and tens of billions of bytes, has no speech results, and on Hindi its cuts collapsed without help. Learned cutting is a later experiment on audio frames only, against a fixed-step control.
- **Our own runtime is lighter for certain, and faster only for a small model with code written for that one model.** We do not write a training framework, graphics-card code, or a general importer.
- **"8-bit" is not the same bits everywhere.** Two 8-bit engines agreed on only about 960 of 1,000 inputs in one study, because of rounding and one x86 instruction that saturates. So the rounding rules go into the model format, and the plain and fast paths are checked against each other on the user's machine (S3.9, S3.11, S3.12). No shipped speech or document product was found that promises the same bits across chip makers.

**Tricks moved from a box-finding model (LocateAnything, 2026-11-24).** It writes a whole box in one step and falls back to a slow path only when the fast one stumbles. The same shape fits Shruti: decode quickly, and search harder only on the stretch the check rejected (S6.17); speak a whole akshara as one block (S5.8); teach "nothing here" with sound that is not ours to write (S6.18); and train one body with a quick and a careful way of answering (S6.19). All four are experiments with nothing run.

**Turning numbers before rounding them (TurboQuant, through Atomic Chat, 2026-11-26).** Rounding to few bits hurts most when a few numbers are much larger than the rest. A sign-flip and a Hadamard turn, which need only additions, spread the large values evenly first. Experiment S3.13 tests whether one scale then does the work of a scale per block. Nothing run.

**Running the same layers more than once (Inkling, re-read 2026-11-23).** The verdict of 2026-11-22, "reading and hearing will not gain", was wrong. Report: `study-inkling-family-2026-11-23.md`.
- In small speech models of the same stored size, looping lowered word errors: 3.72 to 2.98 at 5 million weights (Google, 2023).
- At the same running cost, a plain model is still a little better. So looping buys a smaller download, not a faster or more accurate model. That suits the browser tier.
- Gains stop near three passes. Four was worse than three.
- A looped model broke completely at 4 bits with one scale per layer (84% to 0% in one study), and held with a scale per block.
- Three experiments follow: S6.14, S6.15 and S6.16.

**A data rule (Claude's call, 2026-11-17):** the first model trains only on sets where a person wrote the text and the pairing was not made by a model. Sets whose audio and text were matched by a model wait until our own hearing model can match them again.

**The name:** three products already use "Shruti" for speech: two government court tools and Udgam's model. Shruti stays the project's name. Its public product name is still open.

## Beside ElevenLabs and Sarvam
- **ElevenLabs** (Eleven v4, September 2026) and **Sarvam** (22 Indian languages) both run in their own cloud. On a Hindi test board their best hearing models score about 3.7% to 5.5% word error. Ours will be behind that at first.
- **What Shruti has that they lack:** it runs on your own machine, it writes each word in your script, it is built for cheap fixing, and its numbers are read back in two codes. A checker for gender and respect forms in Hindi is planned first, because their dubbing has no control for it.

## Languages
Changed 2026-11-23 (Devansh): the other Indian languages are worked on alongside Hindi, English and Hinglish, not after them.

How, without losing accuracy (Claude's calls):
- **Built for every script from the first day.** The akshara rules are generated from Unicode's files for nine scripts at once (L1.7). The model's design does not assume Hindi.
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

## Feasible?
Yes. The honest cost of "everything our own" is that the first app waits for our own trained model, and that model will hear less accurately than the large ones at first. Shruti's value has to come from what happens after hearing. How we get that model is being debated in decision 0014.

## Status
Nothing built yet. The shared core it stands on has started in the `lipi` repository.
