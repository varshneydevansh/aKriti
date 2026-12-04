# 0010: How aKriti reads a page, and what the workbench shows

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/akriti-pipeline-workbench/

## The question
Who decides where the text sits on a page, our integer code or a model, and in what order do the sources of text run? What must the review screen show for each piece of a page, measured against Datalab's playground?

## The options
Terms used below:
- **Akshara**: one written syllable of Devanagari, such as कि. **Drafter**: whatever proposes text. **Checker**: our integer code that accepts a line or sends it to a person.
- **Text layer**: the text with positions that a PDF carries beside the picture of the page. **Raster**: the page as 8-bit grey pixels.
- **Hashed**: fed into a receipt (the per-line record anyone can re-check), so identical on every CPU. **Unclaimed ink**: dark pixels that no line or mark accounts for.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. Layout first** (advocate 1): integer code alone finds blocks, their kind and order | boxes before any model, 63–86 ms on the M4 (measured); one set of boxes for every drafter; unread ink is visible | hand rules sit below trained layout, 64.45 and 60.10 against 85.54 on re-captured pages; 1,700 hashed lines against a budget of 1,000; refuses photographs | 6–10 weeks (cross-examiner; the brief said 2) |
| **B. End to end** (advocate 2): one model gives type, box, turn and text; integer guards test it | geometry is a claim, not trusted code; fewest hashed lines, about 800 (est.); reads stamps and turned text | the 0.9B candidate was never trained to give boxes; 102–192 s a page on a phone, so a server in each court; weights decide what exists on the page, beyond 0004 | months, plus our own model runtime, 2,500–3,500 lines (est.) |
| **C. Hybrid** (advocate 3): integer geometry everywhere, hard regions to the model as crops | model cost only where needed; clean print needs no model; boxes at once | pays A's geometry and B's runtime; a region wrongly called easy fails silently; "our own line reader" as drafter shares the checker's errors | A plus B's runtime; the brief's 800 lines count neither |
| **D. Text layer first** (cross-examination): the PDF's own text and positions are the draft | no weights and no runtime; fits new filings, since registries bounce PDFs that are not searchable (secondary source) | old scans stay unread; share of pages with a text layer is unmeasured; needs our own PDF reader | PDF reader and image decoders, about 2,500 lines (my estimate) |
| **E. Integer lines, claimed blocks, cheapest drafter first** (chosen) | hashed geometry stops at the line; v0 ships with no model; one try per line keeps the error rate honest | more lines go to a person; stamps and handwriting unread in v0; block types are thin without a model | D's reader, plus line cutting already on the roadmap, about 1,000 lines (est.) |

## Decision
**E.** Our integer code alone cuts the raster into lines, marks and unclaimed ink, and only that is hashed; block type, reading order and a stamp's words are unhashed claims from a drafter; drafters run cheapest first (text layer, font map, later the model on crops), and v0 ships with no model. It is A's partition narrowed to lines, in D's order, without C's router.

- **Where the line falls.** Hashed: raster, line boxes, a quarter-turn per line, the ink split, margins, verdicts. Unhashed: grouping into blocks, type tag, order, stamp words. Receipts are per line (roadmap A5.1), so no block reaches a hash. Line cutting is owed under every brief (B re-cuts lines inside each box as its own guard): A2.1, A3.2, A3.4, A3.8.
- **No model in v0, no router, no second accept.** Constraint 1 makes any weights cost our own runtime, and 0004 lets weights propose text only. Nothing predicts "hard": a line the checker fails, or ink nobody claims, goes to a person, and a later model re-read only pre-fills the person's answer. Two tries at one threshold would break the stated error rate (cross-examination, point 3).
- **Screen, copied in spirit** (playground opened today): page left, cards right, hover links both ways; boxes numbered in reading order and coloured by tag; tabs Blocks, Text, JSON and Queue, with Markdown and HTML as exports marked "view, not the record"; filter chips as in Extract ("Pass", "Value Incorrect", "Unresolvable"), ours by verdict and reason; a footer with checker version, receipt hash and time per stage. Tags are a closed set: TEXT, MARK (stamp, seal, signature), TABLE (ruled only), IMG, UNREAD. H1 or FORM appear only as "drafter says".
- **Better, and not copied.** Each card: snippet, verdict (accepted, ask, unread), the friend and rule ID that flagged it, and who drafted it. A doubtful akshara shows its crop beside each rival with the integer margin. A MARK card says "reads: TRUE COPY 12-03-2019" and which lines it covers, never "valid" (draft Reg. 19(1)(h)). A turn badge per line, an unclaimed-ink layer, and a re-check button that re-runs the checker and shows the same receipt hash. Not copied: a decimal per block and an overall percentage (0.977 and 96.9% are the homepage animation; the playground shows none) — the header reads "190 accepted, 19 ask, 5 unread", plus the measured error rate after A4.2; handwriting shown as plain TEXT with no doubt (the 1854 letter); one FORM box round seven fields; fast and accurate modes; cloud upload; Segment and Extract in v0.

## What we give up
- **Machine reading of scans with no text layer, of stamps and of handwriting, in v0.** They show as UNREAD and a person types them. Most old records are such scans (637 crore pages digitised by end-2025).
- **A second chance for the machine.** Every failed line costs a person's time, even where a model re-read would have been right.
- **An ink check on typed PDFs.** Turning a typed PDF into pixels needs a font renderer of our own, which is out of budget. Those pages say "text from the file, not checked against ink".

## What would change this decision
- **The first step's integer cutter gets under 90% of hand-marked lines right on scans and photocopies** (a merge, split or miss is wrong). Line boxes then become model claims tested by unclaimed ink: option B.
- **Fewer than 5 of the 10 e-filed PDFs carry a usable text layer.** v0 cannot ship without a model, so the drafter's runtime moves ahead of the workbench.
- **On the 60-page set (A1.3), over 40% of scan lines still fail after text layer and font map.** Whole-page drafting on a server inside the court replaces per-crop reads.

## First step
One experiment, five days on the M4, card committed before the run. Thirty real pages, kept out of the public repository: ten e-filed PDFs, ten old scans, ten stamped photocopies (five photographed). Days 1–2: tally stamps, turned regions, handwriting and text layers; hand-mark about 900 lines. Days 3–4: a 200-line integer line cutter; PaddleOCR-VL with its layout network as the baseline (experiment only). Day 5: per source, lines found, merged, split, missed; unclaimed ink; and each scan decoded by two JPEG decoders, counting pixels that differ.

## Touches
- **`lipi` 0004 (open weights):** read more narrowly. Weights read crops; they never find lines. Which weights waits for A1.1 and A1.4; v0 needs none.
- **0006 Languages:** depends on it. One Rust crate cuts lines in the service, the phone and LibreOffice. v0 moves no page off the desk, so no TLS. When a model runs on a court server (draft Reg. 48(1) keeps it inside the court), pages travel, and this record takes the transport crate chosen there; it picks none.
- **0007 Niyam:** untouched.
- **0008 Identity and encodings:** depends on it. Line boxes and receipts are fixed-layout bytes; JSON, Markdown and HTML are views. The page hash is over the raster, and the receipt also names the source file's hash and the decoder version. Cryptography here is SHA-256 only (L2.3).
- **0009 Screens:** depends on it. Hover makes no request; re-check is one loopback request to native Rust, so the workbench needs no Wasm. Its test page should draw this experiment's hand-marked boxes.
- **Roadmap:** new items before A2.1, costed in no brief: our own PDF container reader, Flate, baseline JPEG (grey channel only) and G4 fax decoders. JBIG2 and JPEG 2000 pages are refused in v0. A1.5 moves into the first step. Mohar (A3.4) finds marks; it does not read them.
- **Constitution:** Art. 19 gains a budget of 1,000 lines for hashed geometry and a separate one for decoders. Art. 21 must name the "one stated resolution"; the first step reports what real scans use.
- **Workbench spec and `projects/akriti.md`:** "how sure" becomes verdict plus reason. "Overall Confidence 72%" and "Helper Votes" leave the mocks.
