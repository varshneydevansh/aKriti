# Credits: data and ideas we use

**Started 2026-11-23.** Devansh's rule: every data set and every idea we bring in is cited, carefully. This page is the list. It follows the motto: account for every bit, and for where each idea came from.

## Rules
1. **Cite before use.** A data set or an idea gets a line here before the commit that uses it.
2. **Say what we took and what we did not.** "Took the record shape, not the weights" is a complete entry.
3. **Each model ships with a card** that lists every training set, with its version, licence and hash.
4. **A commit that uses an outside idea names it** in its message, on a line that starts `Idea-from:`.
5. **Read the licence again on the day of download.** Licences below were read on the dates shown. Nothing here has been downloaded yet.
6. **Ideas are free to reuse; words and code are not.** We write our own code and our own text. We do not copy either.
7. **Every example we show is marked** as a real run or as an illustration written by hand.

## Speech data (read 2026-11-11)

| Data set | Made by | Licence | Our use | Source |
|---|---|---|---|---|
| IndicVoices | AI4Bharat | CC-BY-4.0 | train | [paper](https://arxiv.org/abs/2403.01926), [card](https://huggingface.co/datasets/ai4bharat/IndicVoices) |
| Kathbath | AI4Bharat | CC-BY-4.0 or CC0 (card and tag differ) | train; its test part as a test | [paper](https://arxiv.org/abs/2208.11761) |
| Vaani | IISc and ARTPARK | CC-BY-4.0 | train; the part with no text waits for our own model | [paper](https://arxiv.org/abs/2603.28714), [site](https://vaani.iisc.ac.in/) |
| SPRING-INX | IIT Madras | CC-BY-4.0 | train | [paper](https://arxiv.org/abs/2310.14654) |
| Common Voice, Scripted Speech 27.0 (data cut 2026-09-11) | Mozilla and volunteers | CC0 | train | [release list](https://github.com/common-voice/cv-dataset/tree/main/datasets/scripted-speech) |
| FLEURS | Google | CC-BY-4.0 | test only | [card](https://huggingface.co/datasets/google/fleurs) |
| Svarah, Lahaja | AI4Bharat | CC-BY-4.0 | test only | [Svarah](https://huggingface.co/datasets/ai4bharat/Svarah), [Lahaja](https://huggingface.co/datasets/ai4bharat/Lahaja) |
| MUCS 2021, part 104 | challenge organisers | CC-BY-SA-4.0 | test only | [OpenSLR 104](https://www.openslr.org/104/) |
| MUCS 2021, part 103 | challenge organisers | **unread**: the page links to a Microsoft licence page that no longer opens (checked 2026-11-24) | **not used** until the terms are read | [OpenSLR 103](https://www.openslr.org/103/) |
| Rasa | AI4Bharat | CC-BY-4.0 | the voice | [card](https://huggingface.co/datasets/ai4bharat/Rasa) |
| SYSPIN | IISc | CC-BY-4.0, terms page still to read | the voice | [page](https://vaani.iisc.ac.in/dataset/syspindataset) |
| Shrutilipi | AI4Bharat | CC-BY-4.0 | **not used**: its text was matched to audio by a model | [paper](https://arxiv.org/abs/2208.12666) |
| RESPIN | IISc | not known; behind a request form | **waiting** | [page](https://spiredatasets.ee.iisc.ac.in/respincorpus) |

Also used: the Unicode Character Database files, under the Unicode licence, pinned in `lipi`.

## Ideas

| Idea | From | What we take | What we do not | Used in |
|---|---|---|---|---|
| A page record of regions with ids; a draft may only point to a region that exists; "none of these" as a choice | Cactus Compute, [Mirage](https://cactuscompute.com/blog/mirage) | the shapes and the rules | the weights and the engine | aKriti A1.7, A2.8, A2.9 |
| Name the text pieces that already exist (heading, table cell, footer) instead of writing the layout out. In the maker's own test this part gave the gain: removing it cost 8.1 points, swapping the reader cost 0.4 | LlamaIndex, [OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1) and its [post](https://www.llamaindex.ai/blog/introducing-ocria-nano-1) | the idea | the weights and anything they output. Its licence bars competing readers and counts a model trained on its output as a copy | aKriti A3.13 |
| A line reader built only from convolutions | OCRia-nano-1, and PP-OCRv6 ([paper](https://arxiv.org/abs/2606.13108)) | the shape, to be tested on Devanagari | the weights | aKriti A2.12 |
| Use a PDF's own text first; judge each font's map; know an old font by its glyph shapes; record why a page was re-read | LlamaIndex, [LiteParse](https://github.com/run-llama/liteparse/) (Apache-2.0) | the ideas | the code. LiteParse trusts the text layer and never checks it against the pixels; we check it | aKriti A3.3, A3.10, A3.11, A7.1 |
| Reading order by cutting a page at its empty bands (XY-cut) | Nagy and Seth, 1984 (citation not yet re-read), as used in LiteParse | the method | | aKriti A3.12 |
| Character scores hide line errors: 98.8% of characters, 63.5% of whole lines, printed Hindi | Mathew, Mondal and Jawahar, "Towards Deployable OCR Models for Indic Languages" ([paper](https://arxiv.org/abs/2205.06740)) | the way we score | | aKriti A1.9 |
| A small reader falls from 93.6 to 58.3 moving from clean rendered text to real Devanagari scans | "Can OCR-VLMs Read Devanagari?" ([paper](https://arxiv.org/abs/2606.29213)), abstract only | the reason we test on real scans | | aKriti A1.6, A1.8 |
| Score a box finder at a strict overlap (0.95) as well as a loose one; an explicit "not on this page" answer | NVIDIA, [LocateAnything-3B](https://huggingface.co/nvidia/LocateAnything-3B), [paper](https://arxiv.org/abs/2605.27365). Model card read 2026-11-24; paper not read | the way of scoring; the second supports our "none of these" | the weights: 3 billion, graphics card only, research use only, and it samples at random by default | aKriti A7.6, A2.9 |
| Three tricks, to be tested at our size: write a whole unit in one step and use the slow path only where the fast one stumbles; train one model for both paths; train with requests that have no answer | NVIDIA, [LocateAnything-3B](https://huggingface.co/nvidia/LocateAnything-3B), which does this for boxes | the tricks, moved to aksharas, lines and sound | the weights | Shruti S5.8, S6.17 to S6.19; aKriti A2.13 |
| One speech model trained with two ways of writing its answer | Watanabe and others, 2017, hybrid CTC and attention (from memory, not yet re-read) | the baseline for S6.19 | | Shruti S6.19 |
| Screens that stay fast: build only what is on screen, cache what was already laid out, and hold every action to a time limit | Zed's [gpui](https://crates.io/crates/gpui) (Apache-2.0); crate page read 2026-11-24, design known from Zed's own posts, not re-read | the three habits | the framework. Our screens stay pages in the browser (arch-0009) | aKriti A6.7, A6.8; DoKey D5.9 |
| Turn a vector by a random rotation before rounding it, so few bits lose little | Zandieh and others, Google, TurboQuant ([paper](https://arxiv.org/abs/2504.19874)), not re-read today; met through [Atomic Chat](https://atomic.chat/), which builds it in | the idea, with a sign-flip and Hadamard turn so it stays in whole numbers | Atomic Chat's speed figures, which are the maker's own and for large graphics cards | Shruti S3.13 |
| A map of reasons to hold back (not on the page, cannot be read, the page cannot settle it) and a record that keeps the reason, a best guess and the next step | BharatGen, [Patram 1.5](https://bharatgen.com/blogs/introducing-patram-1-5/), read 2026-11-26 | the map as our trap-page test plan; the shape of the record. Our reasons come from the check that failed, not from the model | the weights, in any tier (Devansh, 2026-11-26). Its abstention examples are illustrations written by hand, and its blog says so | aKriti A1.10, A4.5 |
| Cut a page into overlapping tiles where each overlap has one owner; features from two depths; shrink by a learned choice, not an average | Allen Institute for AI, Molmo2, on which Patram 1.5 is built (same weight count, same settings but for the tile limit), with Google's SigLIP 2 encoder; as described for Patram | the three ideas, at line scale | both models | aKriti A2.14, A2.15 |
| Whole-number-only inference | Jacob and others, 2018, [paper](https://arxiv.org/abs/1712.05877) | the method | | Shruti S3 |
| A reference, a shipped implementation and a check between them | PyTorch compiler devlog, [post](https://docs.pytorch.org/devlogs/compiler/2026-07-25-pytorch-a-reference-language/) | the three-part check | | Shruti S3.9 to S3.12 |
| The same bits on every machine, for a model | Karim, 2026, "Deterministic, Reproducible Inference in Exact Integer Arithmetic" ([paper](https://arxiv.org/abs/2611.13730)); its software is called tritify | the goal; it covers language models only | | Shruti S3.12 |
| One label set shared across Indian scripts | Tag-Team, [paper](https://arxiv.org/abs/2305.19584) | to be tested | | Shruti S6.12 |
| A hash tree with proofs that an entry is in it | Certificate Transparency: [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962.html), which working logs still follow, and [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162.html), which replaces it on paper. The tree and both proofs are the same in the two | the tree and the two proofs | the log service and its entry format | lipi L2.4, L2.5 |
| A deal is live only when everyone affected has signed | R3 Corda | the rule | the platform | DoKey D2, Vinti |
| Say "Inserted" only when the text truly arrived | [Voice Studio](https://voicestudio.sh/) | the wording rule | | Bolio |
| Running the same middle layers more than once, with a learned gate that at first blocks the loop's message | Thinking Machines, [Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/) (20 Nov 2026; 26.4 billion weights; not Inkling 2 Small, which has no loop) | the idea, to be tested | the model | Shruti S6.14, aKriti A2.11 |
| More passes read documents better: 86.6 with one pass, 92.1 with three, on OmniDocBench 1.6 | Thinking Machines, the research model [TML-d24-varloop-research](https://thinkingmachines.ai/model-card/tml-d24-varloop-research/). Maker's own score; the pairing of score to pass count is read from a chart | the evidence | the model | aKriti A2.11 |
| Shared layers in small speech models, same stored size: word errors 3.72 to 2.98 at 5 million weights. Sharing alone gives 3.45; the rest comes from low-rank layers | Hernandez and others, Google, 2023, "Sharing Low Rank Conformer Weights…" ([paper](https://arxiv.org/abs/2303.08343)) | the evidence and a baseline | | Shruti S6.14 |
| Looped speech model, same stored size: 14.07 to 4.59 at 7.7 million weights, with 12 loops, so far more running cost. Plain looping alone did less; their additions made it pay | Kaloga and others, Idiap, 2026, "Test-Time Compute Scaling for ASR with Depth-Conditioned Looped Transformers" ([paper](https://arxiv.org/abs/2606.04678)) | the evidence and a baseline | | Shruti S6.14 |
| At the same running cost, one shared layer is a little worse (1.9 to 2.2), for 93% fewer stored weights | Rolland and Abad, Interspeech 2025, "Exploring Shared-Weight Mechanisms…" ([paper](https://www.isca-archive.org/interspeech_2025/rolland25_interspeech.pdf)) | the honest cost | | Shruti S6.14 |
| In a looped model, how finely the activation scale is shared decides whether 4 bits work. One scale per tensor: 84.1% falls to 0.0%. One scale per block, same 4 bits: accuracy returns. Bit width is not the cause | Ingolfsson and others, 2026, "Quantizing Recursive Reasoning Models" ([paper](https://arxiv.org/abs/2607.16237)). Measured on Sudoku, not speech | the warning and the fix | | Shruti S6.15 |
| Sound features as whole-number bins (dMel) | Bai and others, 2024, [paper](https://arxiv.org/abs/2407.15835) | to be tested | | Shruti S6.16 |
| Results change from run to run on one machine, because the batch size changes and the arithmetic is not the same for every batch size | Thinking Machines, [post](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/). It mentions other hardware only in passing and does not test it | the lesson: fix the arithmetic, not the luck. Our model must also give the same bits for any batch size | | Shruti S3.12 |

## Ideas and standards used by DoKey (added 2026-11-24)

These rows were missing. The D rows used them before this page named them.

| Idea or standard | From | What we take | What we do not | Used in |
|---|---|---|---|---|
| Like or comment on one answer; a few matches a day; a quiet chat fades; signals from behaviour | [Hinge](https://hinge.co/) | the interaction ideas | its design, text and code | DoKey D4.6 to D4.9 |
| Shared expenses, pools, and settling up with few payments | [Splitwise](https://www.splitwise.com/) | the idea of a running balance and a settle-up step | its design and code | DoKey D3 |
| Ed25519 signatures | [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032.html) | the standard, through an audited library | our own cryptography | lipi L2.9, DoKey D1, D2 |
| Push messages from our server to a browser | [RFC 8030](https://www.rfc-editor.org/rfc/rfc8030.html), [RFC 8291](https://www.rfc-editor.org/rfc/rfc8291.html), [RFC 8292](https://www.rfc-editor.org/rfc/rfc8292.html) | the three standards | any vendor's kit | DoKey D5.10 |
| Aadhaar's signed QR code | UIDAI: the Aadhaar Act, section 8A, and the offline-verification regulations as amended 9 Dec 2025. UIDAI's own format manual no longer opens, so the byte layout was read from the open decoder [pyaadhaar](https://github.com/Tanmoy741127/pyaadhaar) and must be confirmed on our own cards | the format and the signature check, in our own code | their code; the Aadhaar number, the photo and the QR data are never kept | DoKey D6.6 to D6.9 |
| Settling a group's debts: the simple pairing rule and its bound; the true fewest payments is a hard problem in general | Verhoeff, "Settling Multiple Debts Efficiently" ([paper](https://wstomv.win.tue.nl/publications/settling-debts-problems.pdf)); Pătcaş ([paper](https://arxiv.org/abs/1111.3663)) | the two methods | | DoKey D3.5, D3.8 |

## Tools and habits for keeping the code sane (added 2026-11-24)

| What | From | What we take | What we do not | Used in |
|---|---|---|---|---|
| Four structure checks for Rust: module cycles, tangles, leaked fields, shallow modules | [deslop-please](https://github.com/deterministic-machines/deslop-please) (MIT, version 0.1.4), after Ousterhout's book "A Philosophy of Software Design" | the tool itself, as a build-time check like our lints. It never ships | its allow file as a way to hide errors | lipi L2.10, then every repository |
| Say the task back before starting; stop after two failed fixes on one assumption; a review finding needs a run that shows it; prefer deleting | [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT), by poteto | the four habits, in our own words, in the hand-over template | the plugin itself; its rule against comments, because our commits teach; its view that plans are not needed; its panels of several large models | the hand-over template in the roadmap |

| Agents report what got in their way, in a fixed form; test a set of instructions by removing parts of it; record cost and success per task | Uber, ["How Uber Evals 1 Million Agent Skill Invocations a Month"](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/), 23 Nov 2026 | the papercut line, the practice row as the place to test our template with and without a rule, and the record of which agent passed first time | its tooling and scale | the hand-over template; lipi L2.11 |
| Score an agent's run three ways: code checks, guards that block forbidden actions, and repeats to get a pass rate; real keys never reach the agent | Together AI, [Hurdle](https://www.together.ai/blog/introducing-hurdle-run-agent-evals-on-your-api-skills-and-docs), 25 Nov 2026 | the three kinds of check, as a few lines in our own `xtask`; the stand-in keys rule | the library. It drives only two agents and needs their rented sandbox for guards | lipi L2.11; DoKey D0.4 |

## Ideas read and not taken

| Idea | From | Why not |
|---|---|---|
| Learned cutting of bytes into chunks | H-Net, [paper](https://arxiv.org/abs/2507.07955), and [Cartesia's post](https://www.cartesia.ai/blog/from-tokens-to-bytes-part-2) | Shown against the usual tokens only at about 0.7 to 1.6 billion weights; small models were tested only on DNA. Untested at our size, and aksharas are an exact unit we already have |
| A faster way to fit clusters | e-means, [paper](https://arxiv.org/abs/2611.09501) | Nothing of ours fits clusters yet. Its lesson is kept: an idea counts when it reaches the same result in less training |
| Training labels kept only when two outside readers agree, and a small model taught by a big one | OCRia-nano-1 | The labels come from other models, and the filter threw away 53% of lines in scripts like ours, keeping the easy ones. Our labels come from printing text we already hold and scanning it (A1.8) |
| An app that downloads and runs other people's models on your machine | [Atomic Chat](https://atomic.chat/) (Apache-2.0) | We ship our own models, so a launcher has nothing for us. Its one technique is taken above |
| A Python toolkit for drawing, converting and scoring boxes | Roboflow, [supervision](https://github.com/roboflow/supervision) (MIT), read 2026-11-24 | It is built for objects in photos and video, and it is Python, so nothing of it can ship. It may be used inside an experiment to score a region finder the standard way (A7.6); it gets a line above on the day it is |
| Small voices trained on another model's audio | tiny-voca, [Alpa](https://alpa.blog/report) | Audio or labels made by another model are borrowed weights by another road |

## Bars we measure against, not sources

Udgam Labs' Hindi model, Adalat AI's Koyal, PaddleOCR's Devanagari reader, IndicOCR, LiteParse with OCRia-nano-1 (if its licence allows measuring; it publishes no score for any Indian script), and BharatGen's Patram 1.5 (7.8 billion weights; every score is its maker's own, on English items; no Hindi number). Their numbers are quoted with their makers named, and re-measured on our own harness before any comparison is published.
