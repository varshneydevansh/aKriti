# Indic Visual Bandwidth and Reward Audit Plan

**Recorded:** 2026-10-23  
**Status:** Source assessment and planned, unrun experiments. No model selection, implementation, download, training or benchmark result.  
**Reference:** [90] in [the engineering bibliography](akriti-research-reference-index.md).

## 1. Scope and disposition

Keep aKriti general-purpose and VLM-first. Document-VLM controls and complementary owned native-text/CPU-reader controls may proceed in parallel. Neither a complete OCR engine nor a universal decision model is a prerequisite for all visual experiments. Vinti is a downstream product, not the definition of this reader.

Adopt the evaluation discipline now; prototype visual-budget allocation after fixed reader controls exist. Keep learned routing, reward-based training, mixed-precision execution and speculative/diffusion decoding experimental. This assessment does not select a base, change the shared decision contract or authorize execution.

External systems remain research references, not implementations, processors, teachers, label sources, verifiers or product backends. Any open-weight initialization requires separate approval and license/version/role/lineage records. No artifact is approved by citing the paper.

## 2. Source findings and corrections

The preceding assessment read the full 37-page technical PDF, including benchmark footnotes, appendices and example limitations. These are author-reported findings, not independent reproductions or aKriti results. Preserve the exact report version or an archival hash before an authorized reproduction; none is recorded here.

| Finding | Correct scope |
|---|---|
| 34 reward components, including 12 penalties | Not 34 scores plus 12 penalties; Appendix B.4 |
| 90.5 headline olmOCR score | Three table/math categories, not the full benchmark; Table 3 |
| Full olmOCR scores 84.6 and 83.5 | Different protocols; Tables 16 and 17 mix own runs and published baselines, not an identical-budget comparison |
| ParseBench mean excludes visual grounding | Does not establish box or region-verification quality; Tables 3-4 |
| More visual tokens help small text | Same-raster enlargement: 83.5 to 84.4; fresh larger render: 85.9; Table 15 |
| Projector-only tuning improved probes but hurt transcription | olmOCR 71.0 to 48.0; Appendix C; proxy improvement is not task improvement |
| 4,734 decode tokens/s | One B200, optimized stack and about 0.69B draft; excludes time to first token; Appendix E |
| Quantization delta -0.0039, interval [-0.0083, +0.0006] | Interval crossing zero does not establish equivalence; Appendix E |

The training-resolution comparison uses a 30k-page SFT subset, not every training configuration. Its inference downscaling result motivates a controlled visual-budget experiment, not a conclusion about every reader, script or CPU. The report does not establish the Indic accuracy or selective-reread policy proposed below.

The source's external-VLM annotation/correction workflow is outside our ownership boundary. Its shipped transcription behavior and benchmark score also do not establish all layout-related reward capabilities described in its training framework.

## 3. Concepts: what is actually being changed?

Distinguish three bottlenecks:

1. **Source information:** a scan may genuinely lack a stroke, or a crop may exclude a vowel mark. Upsampling cannot recover unobserved evidence. A vector PDF may permit a fresh, more detailed render; a fixed scan does not acquire new detail by being enlarged.
2. **Visual representation:** resizing, patch extraction and merging determine visual tokens per glyph. Enlarging an existing raster can change this allocation without adding source information. Record actual processor output, not just requested DPI.
3. **Reading and output:** the decoder can still substitute a plausible word, omit rows, misbind cells or exhaust its output budget even with adequate visual input.

Visual patches are not text BPE tokens. Changing a text vocabulary does not automatically preserve more visual strokes or reduce the image feature sequence. Character probes are diagnostic measurements, not proof that information is absent or that final reading improved.

For Indic evaluation, declare the Unicode normalization, offset and grapheme conventions. Keep visual order, logical text order and displayed grapheme clusters distinguishable. Generic cluster boundaries alone are not a complete Indic linguistic annotation scheme.

## 4. Owned data and audit path

~~~text
rights-cleared source + source revision
    -> reproducible full-page render and coordinate transform
    -> independently labelled content / geometry / uncertainty
    -> frozen reader condition
    -> attributable candidate observations
    -> deterministic structural checks and scoped visual verification
    -> product policy: retain / bounded reread / abstain / review
    -> immutable aKritiDoc correction proposal
~~~

The arrows describe a proposed evaluation flow, not implemented modules. aKritiDoc stores attributable hypotheses and history; being canonical does not make a value ground truth.

- Use owned synthetic generators and separately eligible human-reviewed real sources. Hold out source documents, templates, fonts and degradation families as appropriate; do not split adjacent crops of the same source across fitting and final evaluation.
- Check that synthetic expected text is visibly rendered after shaping, clipping, rotation and overlays. Generator strings alone do not prove that a glyph survived rendering.
- Treat native PDF text as a candidate completeness/alignment check, not unquestionable visual truth. Include invisible text, broken mappings, stale OCR layers and legitimate printed typos.
- Label unreadable and genuinely ambiguous examples explicitly. Do not force a single answer merely to make a benchmark scorable.
- Start with printed Devanagari/Latin and mixed-script lines. Include matras, nukta, conjuncts, script-specific digits, names, dates, amounts, units, IDs, footnotes and stamp-overlapped regions. Other scripts and handwriting require their own labelled gates.
- Synthetic controls teach mechanics; a small pilot does not establish real-scan or language-wide performance. Private documents and corrections are ineligible for cloud/global training by default.

## 5. EXP-050: separate visual allocation from source detail

**ID:** `EXP-050-indic-visual-bandwidth`  
**Hypothesis:** At a declared accepted-error tolerance, visual-budget allocation can improve critical Indic reading at a useful measured local cost. This is an untested hypothesis, not a novelty claim.

Prerequisites: stable source/render identity and transforms; independent labels; a working owned reader or separately approved compatible initialization; a fixed output/evaluation protocol. Do not import an external OCR pipeline to satisfy missing prerequisites. Park the experiment if the required reader or instrumentation is unavailable.

### Fixed conditions

| Condition | Controlled change | Question |
|---|---|---|
| A: fixed low visual budget | Baseline raster and declared image-token budget | What quality and failures does the inexpensive control produce? |
| B: same raster, larger allocation | Enlarge A's raster; reader weights/prompt/precision unchanged | Does extra visual representation help without new source detail? |
| C: fresh source render | Match B's actual visual-token budget where possible; render from the original vector source | Does added source detail help beyond enlargement? |
| D: selective source reread | A plus at most one bounded, context-preserving original-source crop per page | Does a declared escalation policy improve the quality/resource frontier? |

B and C require paired matched-token comparisons before attributing a difference to source detail. If aspect constraints or processor rounding prevent matching, record the mismatch and do not claim perfect isolation. For fixed raster scans, label C unavailable or a same-source crop control; do not describe interpolation as a fresh high-detail source.

Record requested and effective render dimensions, patch/merge settings, actual image tokens and crop context. Confirming that these measurements are possible is a future prerequisite, not a check performed by this document. A processor may silently cap the budget; requested enlargement alone is not an experimental treatment.

Freeze reader weights, text vocabulary, prompt, decoding policy, output cap and precision across compatible conditions. Mark truncation separately from wrong recognition. A different checkpoint or specialist starts a separate comparison.

### Selection policy and linkage to existing cards

Reuse EXP-035 for bounded region escalation and EXP-042 for correct-candidate recovery. EXP-050 supplies the missing visual-allocation controls, not another competing retry architecture. Keep EXP-043 in-model token deferral separate from page/crop rereading.

Begin with declared deterministic signals: small glyph geometry, clipped context, structural inconsistency and critical-field status. Compare confidence-only, geometry-only, criticality-only and combined policies later, changing one policy variable at a time. An oracle selector is a labelled diagnostic upper bound, never the product result.

Freeze the selector using development data. Audit all labelled non-escalated regions, including confidently wrong readings. Include false escalation, unavailable source, unsupported script and cancellation outcomes. Do not evaluate only the crops the gate chose.

Learned visual heads may later use EXP-047 and separate calibration under EXP-048/036. Acoustic heads remain in Shruti. A text-only plausibility judge, repeated crops or 3/5/7 related voters cannot establish a missing stroke.

### Budget proposal, not execution authorization

The initial mechanics pilot is capped at 12 pages, four conditions, at most 48 full-page passes plus 12 crop rereads, on one declared device, within 30 minutes. This is a proposed maximum, not a claim that the reader will finish or fit. Declare a device-specific memory ceiling before approval; stop at the first time/memory limit and record incompleteness rather than extending it silently.

No training or model download belongs to that pilot. A later source-grouped sealed evaluation needs independently specified sample size, critical-field counts, risk tolerance and uncertainty targets; 12 pages cannot establish deployment safety. Test a second independent source/degradation slice before any promotion.

CPU, Mac accelerator and RTX 2060 profiles are separate runs with their own actual hardware/runtime records. Optional Colab work requires a separately approved cloud-eligible dataset and budget, and follows [the resumable workflow](akriti-colab-resumable-experiment-workflow.md). A cloud run does not establish local deployment readiness.

## 6. Metrics and gates

| Area | Required report |
|---|---|
| Reading | Code-point and declared grapheme error, critical-mark omissions/substitutions, exact names/numbers/units; raw versus normalized text |
| Structure | Cell ownership, row/column/span errors, reading order, duplicate/missing regions and output truncation |
| Source recovery | Correct reading present in initial and reread candidate sets; missing candidates cannot be repaired by ranking alone |
| Selective risk | Wrong accepted critical fields / all accepted critical fields, with counts and intervals; abstentions and unreadable truth reported separately |
| Coverage | Accepted regions / all eligible regions, escalation rate, confidently wrong non-escalated regions and review burden |
| Local cost | Render/crop/gate/read/reconciliation time, p50/p95, cold/warm load, retained buffers/models, process and accelerator peaks, source I/O and cancellation |
| Robustness | Real/synthetic, font/size/degradation, mixed/unknown script, stamps and misleading-context slices |

Use source-document-aware uncertainty estimates; crops from one page are not independent evidence. Define the acceptable critical-error regression before looking at sealed results. A confidence interval containing zero is not an equivalence test, and low average CER can hide changed amounts or names.

Report the full quality/resource table and risk/coverage curves. A faster run at a different accepted-error level is not automatically an improvement. Do not sum overlapping unified-memory counters as if all bytes were distinct, or report compressed weights as total resident memory.

Promotion requires a useful, reproducible frontier on two source slices without source/geometry corruption or increased critical false acceptance beyond the predefined tolerance. Mandatory product review is not disabled by a passing experimental score. Failure leaves the simpler fixed control in place.

## 7. Reward audit before reward training

Use owned deterministic checks first. Construct deliberately damaged outputs to ensure a check detects the intended failure without rewarding empty, duplicated or over-styled answers. These are proposed future evaluation cases, not tests executed now.

| Deliberate defect | What the checker should expose |
|---|---|
| Empty or severely shortened output | Missing content; a vacuously ordered empty sequence must not count as success |
| Repeated lines or unfinished table | Duplication/truncation, not extra coverage |
| Right value under wrong header | Binding error despite correct strings being present |
| Invented formatting or filled blank cell | Unsupported additions despite high recall |
| Plausible typo repair or digit-script conversion | Forbidden rewrite of source text |
| Exact-looking value inferred from an unlabelled chart bar | Estimated quantity, not directly transcribed evidence |

Preserve separate metrics rather than hiding every failure inside one scalar. A penalty with no applicable comparison needs an explicit applicability state; exclude or handle it under a declared aggregation rule, never award accidental positive credit.

Only after these checks and a fixed reader baseline exist should adapter/SFT or later reward-training experiments be proposed. Mutating a reward, its weight and the training data together would not identify which change helped. More reward terms do not make an evaluator independent or correct.

## 8. Source-linked observations and action safety

Use the existing shared decision separation: a visual verifier emits observations, while product policy controls acceptance, recovery, abstention and review. Proposed per-observation bookkeeping must map to a reviewed schema revision before implementation; this document does not declare new executable fields.

Retain source/page revision, region coordinates and transforms, render/reader identity, ordered candidate-set identity, original and proposed readings, reason for reread, evidence availability, calibration scope and dependency lineage. Keep directly transcribed content, inferred quantities, normalized values and presentation distinct.

An unreadable mark stays unresolved. A confidently plausible correction is not observed evidence. Reject stale observations; cancellation cannot later apply an edit. LibreOffice insertion remains preview-first with product-owned permissions and undo. Court-specific review policy remains in Vinti.

## 9. Chronological build and learning sequence

1. **Mechanics and concepts:** learn rasterization, sampling, patch/merge tokenization, coordinate transforms and Indic shaping using owned rendered examples. First deliverable: a source-to-crop provenance fixture, not a model claim.
2. **Fixed controls:** establish available document-VLM and complementary CPU controls in parallel. Freeze reader and output policy; label failure types independently.
3. **Allocation ablation:** after separate authorization, run A/B/C at recorded effective token budgets. Inspect task errors, not only character probes or requested DPI.
4. **Bounded selection:** add D through EXP-035/042; calibrate separately and audit missed errors. Introduce a learned head only if deterministic controls justify it.
5. **Audit objectives:** exercise structural/faithfulness checks on constructed failures before proposing training. Maintain real-source held-out evaluation.
6. **Runtime and optional training:** profile the winning simple control first. Precision changes, packed execution, speculative/diffusion decoding and reward training each need their own isolated budget and gate. Use complete-state Colab checkpoints for authorized training, not as local-performance proof.
7. **Product promotion:** demonstrate source-linked review, bounded resources and cancellation on the actual target device before LibreOffice or downstream rollout.

The research question is whether carefully allocated visual work preserves critical Indic detail at lower measured local cost. Neither selectivity alone nor combining known techniques establishes novelty, a moat, or an advantage over published systems. ASR/TTS conclusions do not follow from this visual experiment; Shruti remains ASR first and unchanged by this plan.
