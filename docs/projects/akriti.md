# aKriti

**One page. Updated 2026-11-17.** Detail: [master spec](../master-spec-2026-11.md) §5. Characters: [brand and friends](../brand-and-friends.md).

## What it is
It reads Indian documents and shows its evidence for every line. It is built for court files first: stamps over text, rotated pages, mixed scripts, old typed fonts.

## Who it is for
LibreOffice users, court registries, banks checking property papers, law firms. Vinti depends on it, so accuracy comes before size.

## How it works

1. **Draft.** Anything proposes the text: the PDF's own text layer, a font conversion, or a vision model.
2. **Check each akshara.** A small integer program compares the claimed letter with the ink and with its look-alike rivals.
3. **Seven friends measure seven different things.** Page angle, lines, stamps, look-alikes, disagreement, formats, and the checker's score.
4. **Accept or ask.** Above a threshold with a stated error rate it accepts. Otherwise a person looks.
5. **Receipt.** Every line gets a small record that anyone can re-check on any computer.

## What you see on screen

- **Hover a line on the page** and the matching text lights up, and the other way round.
- **Each block shows its evidence:** what was read, how sure, and which friend doubted it.
- **Stamps, seals and signatures are outlined,** with what the stamp says and its date where readable.
- **A doubtful akshara shows its rivals** side by side with the crop from the page.
- **Rotated and mixed-script areas are marked,** so you see what was turned before reading.

The full screen design is in the [workbench spec](../akriti-workbench-ui-product-spec.md). The viewer is built once here and reused in Vinti, where only the right-hand panel changes.

## Two tiers (from Devansh's ruling of 2026-11-16)

| Tier | Where it runs | What matters most |
|---|---|---|
| **Accurate** | Vinti, courts, companies | Getting it right. Size comes second |
| **Small** | LibreOffice, Collabora Office, FilterTube, a phone | Fitting and being fast. Some mistakes are acceptable |

Both tiers use the same Rust runtime and the same exact check. In the accurate tier the heavy reading can run on a court's machine, a district machine or a government data centre. Acceptance always happens at the court that owns the case.

## What is new

| New thing | Why it matters |
|---|---|
| The same verdict on every computer | A court and a litigant can check each other |
| A stated error rate for accepted text | "At most 1% wrong" is a promise you can test |
| Simple ink counts as a check, with no neural network | In a first test they separated 13 of 21 look-alike pairs in four fonts |
| It says what it cannot see | Identical-looking letters and deliberate swaps are declared outside the verdict |
| The first test set of Indian court pages | None exists |

## What it cannot read
- **Handwriting, Urdu, Kaithi and Modi script.** As designed, aKriti reads printed Devanagari and Latin. Anything else is marked "found, not read" and goes to a person.
- **Stamps, seals, signatures and thumbprints** are one class: ink that is not text, present here. aKriti does not say whose they are.
- **Is a paper genuine?** Three strengths only: a digital signature checked offline; a look-up in the issuer's system, marked "seen"; or ink alone, which proves nothing about the source.

## What it does not promise
A dishonest drafter that tries many look-alike swaps can get one through. Invented and dropped text is caught; honest errors are bounded.

## What we write ourselves
The checker, the seven friends, the scorecard, the bundle format, the service, the workbench and the LibreOffice integration.

**The one borrowed thing:** open weights for the drafter, the part that proposes text. The checker that gives the verdict is trained by us from scratch, so trust never rests on borrowed weights.

**Which weights:** chosen by measurement when aKriti starts (roadmap A1.1 and A1.4). Today's candidates, all under permissive licences:

| Candidate | Size | For | Against |
|---|---|---|---|
| PaddleOCR-VL 1.6 | 0.9B | the only one with a published Devanagari language list | its Hindi token cost is unmeasured |
| Xiaomi-OCR-0 | 0.8B | built on a tokenizer that costs about half as many tokens for Hindi | no published Hindi results |
| A small Qwen3.5 vision model | 0.8B and up | same cheaper tokenizer; general purpose | not trained for documents |

The choice will be recorded with licence, version and hash.

Three more reference points for printed Devanagari, read on 2026-11-17 (makers' own figures):

| Reader | Size | Printed Hindi | Notes |
|---|---|---|---|
| PaddleOCR PP-OCRv5 Devanagari | 7.5 MB | 84.96% | Tiny and open. The newer version dropped Devanagari |
| Bodhan and AI4Bharat IndicOCR | 1.8 GB | 96.0 | Needs a graphics card. Its licence has share-alike terms, so it is a bar to beat, not a candidate |
| Surya OCR 2 | 1.4 GB | 90.3 | Its licence restricts use |

The gap between 85% at 7.5 MB and 96% at 1.8 GB is where a small reader with an exact check can stand. One paper found that scores on rendered text do not carry to real scans (one reader fell from 93.6 to 58.3), so we test on real scans only. No shared test set exists for stamps over text; our 60-page set would be the first.


## What Mirage teaches (read in detail on 2026-11-23)
Mirage is Cactus Compute's 22 MB model that turns a photo into a record: boxes, masks, read text and relations. Devansh asked for it to be read in detail. Full report: `LOCAL_DOCS/claude-finalization-2026-11-01/evidence/study-mirage-2026-11-23.md`.

**What it is.** Five small parts and plain code that joins their results: an encoder, a head that finds boxes, a head that makes masks, a separate reader for text crops, and a small decoder that only writes names and relations and points to boxes. The decoder never writes coordinates or text.

**What it is not.** It is not a document reader, and its weights are not a candidate for aKriti.
- Its reader is Latin-only. Its only scores are about 80% of words right, on cropped street signs. It dropped accents in a user's test (0 of 18) and read other scripts as Latin letters without refusing.
- It has no numbers for pages, forms or handwriting. It keeps at most 32 text regions per image.
- Its training data is not disclosed, and the engine's source is private.
- It has no checking step. It accepts its own reading.

**What aKriti takes, written by us in Rust** (Claude's proposals):

| Idea | Use in aKriti |
|---|---|
| A page record of regions with ids; every value points to a region | aKriti's page record. Boxes are whole pixels of the scan. Each value also says who produced it and whether the check accepted it |
| A draft may only point to a region that exists | "Every value carries its evidence", enforced while the draft is written |
| Geometry from a head, text from a reader on full-size crops, joining by plain code | The exact check sits between reading and joining |
| Each step of the line reader sits at a known column of the image | The ink for each akshara, which is what the checker compares |
| Keep the top few readings at each step, not only the best | The checker gets candidates, and a way to say "none fits" |
| "None of these" is always one of the choices | The model's side of "send it to a person" |
| A mixing step made only of additions and subtractions (Walsh-Hadamard) | Exact in whole numbers, so it suits the small tier. Its accuracy cost must be measured |
| A cheap mask per stamp | Tells stamp ink from the text under it. Untested |

**What this opens.** A Devanagari line reader of our own, a few million weights, trained on rendered lines and tested only on real scans. It would be the small tier's drafter, with no borrowed weights. It needs a taller input than Mirage's 48 pixels, so that matras and dots survive. Training it is about one to three days on one rented graphics card. The line model was already planned for the checker (A2.2); the new rows are A1.7 and A2.8 to A2.10. Borrowed weights stay the first choice for the accurate tier until ours measures better.

The other paper called Mirage (arXiv 2506.17218) is unrelated work on large models and has no use here.

## Ideas noted on 2026-11-22
- **A learned score may only advise.** It can order candidates or say "stop refining". Accept or reject stays an exact whole-number check that anyone can replay.
- **Judge the drafter by calibration:** when it says 90%, it should be right 90% of the time.
- **Land papers:** the parcel number (ULPIN, 14 digits), khasra and khata numbers become checked fields, if land pages turn up in the test set. Many land papers are handwritten or in scripts aKriti cannot read, so those stay "found, not read".
- **Flattening curled pages** uses text-line cues, not a general depth model.
- **The screens stay as pages in the browser** (arch-0009). A native Rust app drawn on the graphics card was studied (Quiet.md): it needs newer graphics drivers than old court laptops have. Its way of measuring speed is worth copying.

- **LocateAnything-3B (NVIDIA, read 2026-11-24):** a 3-billion-weight model that finds boxes from a typed request. Its weights are not usable (research licence, graphics card only). Its tricks are kept and moved to our size: teach the reader that some crops hold nothing (A2.13), and score box finders at a strict overlap (A7.6).
- **gpui (Zed, read 2026-11-24):** a Rust screen framework drawn on the graphics card. The framework is not used; screens stay pages in the browser. Its habits are kept: build only what is on screen, and test the speed of every key (A6.7, A6.8).

## When the check rejects a line (added 2026-11-23)
Three things can be tried before a person is asked: run the model's shared middle again, read the line at twice the size, or send it to the accurate tier. Experiment A2.11 measures which recovers the most lines per second without accepting more wrong ones. The trigger is the exact check, never the model's own confidence, and the number of passes is written into the line's record, so a replay gives the same result. The idea of running layers again comes from Thinking Machines' Inkling models; the combination with an exact check was not found published.

## What LiteParse and OCRia-nano-1 teach (read 2026-11-24)
Reports: `study-liteparse-2026-11-24.md`, `study-ocria-nano-2026-11-24.md`.

**What they are.** LiteParse is LlamaIndex's open document parser, in Rust. OCRia-nano-1, released 2026-11-23, is seven small networks, 8.1 million weights in all, that run inside it on one processor core. It is the same kind of thing as aKriti's small tier, made for Latin first. It shows that a reader this small can work. We still build our own, and use none of theirs.

**What they are not.** They do not check. LiteParse trusts a PDF's own text unless a statistic flags it, and paints that text white before reading the page, so the pixels can never disagree. OCRia-nano-1 has no "cannot read", drops some text without saying so, and publishes no score for any Indian script. Its list of characters for Hindi has no joiner characters and no ₹. Every score is the maker's own. Its weights may not be used in a competing reader, and we do not use them.

| What we take, in our own code | Row |
|---|---|
| A model that only names the lines we already cut cannot invent text. In their own test this part gave the gain, not the reader | A3.13 |
| A reader built only from convolutions is the easiest to run in whole numbers. Untested on Devanagari | A2.12 |
| Judge each font's map before trusting its text; know an old font by its glyph shapes | A3.10, A7.1 |
| A hidden text layer over a scan is another program's guess, not a second witness | A3.11 |
| Reading order by cutting the page at its empty bands | A3.12 |
| Score by whole lines and by the worst page, not only by characters | A1.9 |

**Where we can do better.** The text layer and the pixels are two readings of one page. aKriti checks one against the other, value by value (A3.3), and counts every patch of ink as claimed or unclaimed (A3.8). Neither project does either.

**Open decision: who opens the PDF.** Inside LibreOffice, its own PDF import does. Outside it, aKriti's first version takes page images only. Writing our own PDF reader is not planned.

## What Patram 1.5 teaches (read 2026-11-26)
Report: `study-patram-1-5-2026-11-26.md`. Devansh's ruling: its weights are not used in any tier. It is read to check our ideas and to find what we are missing.

**Where it comes from.** It is a fine-tune, not a model trained from nothing. Its parts are Google's SigLIP 2 image encoder and the Allen Institute's Olmo-3-7B language model, and its weight count equals the Allen Institute's Molmo2-O-7B exactly. Its training data is not disclosed. There is no paper.

**What it does not have.** No positions: it "carries no coordinates". No Hindi score: every test was run by its makers, on English items. Nothing outside the model checks its "I don't know", and on an outside test of made-up answers it ranks 14th of 21. Its abstention examples are illustrations written by hand, which the blog states.

| What we were missing | Row |
|---|---|
| Trap pages that test honesty, with the wrong answer written down | A1.10 |
| A reason on every held-back value, with the best guess kept beside it | A4.5 |
| Tick boxes and blank fields as three clear answers | A3.14 |
| How readable a region is, measured in plain code | A3.15 |
| Tables as rows, columns and merged cells | A3.16 |
| Asking for one part of a page | A7.10 |
| Overlapping windows where each overlap has one owner | A2.14 |
| Features from two depths, so small marks survive | A2.15 |

**Where it will stay ahead.** Open questions about a page, charts, and choosing by meaning. aKriti does not plan those. A check also cannot read what the drafter missed.

## Beside Sarvam
Sarvam sells Indic document reading from its cloud at about ₹0.50 a page. aKriti differs in three ways: it runs on the user's own machine, it shows its evidence for every line, and its verdict can be re-checked on any computer. On raw reading accuracy a large cloud model will lead at first.

## Stages

| Stage | You end with |
|---|---|
| Your own small model (weeks 14–22) | the integer checker; how small it can be and still catch errors |
| aKriti (22–34) | a viewer, a 60-page court test set, the friends, the stated error rate |
| LibreOffice | built into LibreOffice itself, in its own C++ style: a scan opens as a document whose paragraphs keep their place on the page |
| Later | the small tier in Collabora Office, and in FilterTube to read thumbnails and help blur or hide them |

## The one open question
How small can the checker be and still catch errors? Nobody has published that. It is the first experiment, and the answer decides the design.

## Feasible?
Yes, if that experiment goes well. If simple ink checks do most of the work, the design gets much smaller.

## Status
Nothing built yet. One toy measurement done on four fonts. The shared core has started in `lipi`.
