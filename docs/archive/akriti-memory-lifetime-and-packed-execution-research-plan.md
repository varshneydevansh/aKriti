# Memory Lifetime and Packed Execution Research Plan

**Recorded:** 2026-10-23  
**Status:** Planned and unrun; no architecture, model, runtime, kernel or artifact selected.  
**References:** [91]-[95] in [the engineering bibliography](akriti-research-reference-index.md).

## 1. Scope and transfer boundary

The archive-processing analogy asks whether dependency-aware order reduces simultaneous live representations. It does not authorize consuming original documents or model files. Keep source artifacts immutable and available for evidence review and later reads.

aKriti remains a general-purpose VLM-first platform with complementary CPU/native readers. Apply this plan to measured visual/runtime bottlenecks; a complete OCR engine, memory planner or packed kernel is not a prerequisite for all VLM work. Vinti remains downstream.

Shruti's [companion plan](../../Shruti/docs/HATCHZIP_INSPIRED_MEMORY_LIFETIME_RESEARCH.md) independently studies acoustic state and source retention. Share bookkeeping/measurement concepts, not acoustic and visual verifiers or their calibration. Shruti stays ASR first; this visual plan does not select audio behavior.

## 2. Source map and what does not transfer

The preceding research read the extractor's project/mechanism documents and checked the four paper abstracts. Detailed algorithm review and target-specific profiling remain prerequisites; author results are not independently reproduced here.

| Reference | Useful idea | Required limit |
|---|---|---|
| [91] Reverse-unit extraction with durable progress before reclamation | Track the last consumer and recovery dependencies | No destructive document/weight consumption or archive disk-speed claim |
| [92] IO-aware attention tiling | Consider transfers and materialized intermediates, not FLOPs alone | No automatic CPU/short-sequence gain or bitwise parity |
| [93] Streaming acoustic history caching | Prior art for avoiding repeated work | Not evidence that a visual model can discard cross-region context |
| [94] Lookup-based low-bit CPU arithmetic | Investigate compact execution rather than compact files alone | LLM shapes/results do not establish document-reader performance |
| [95] ASR projection/feed-forward bottlenecks | Profile operators before choosing an attention optimization | Acoustic workload observation, not an aKriti bottleneck diagnosis |

Use owned implementations. No outside engine, processor, teacher output, label source, verifier or kernel implementation enters through this plan. Any compatible open-weight initialization needs its own approval, license and provenance.

## 3. Proposed visual resource ledger

~~~text
immutable source + page/render identity
    -> page raster / source-resolvable crops
    -> visual features and required global context
    -> structured reading / candidates
    -> source-linked observation and policy decision
    -> optional bounded reread / human review
~~~

For every representation record owner, bytes, aliases, source revision, transform, consumers, asynchronous completion, reuse point and regeneration cost. Reclaim scratch or redundant derived buffers only after the last consumer finishes. Releasing a page raster is different from deleting its backing source.

A crop can need neighboring matras, table headers, footnotes, legends or stamp context. In-model cross-region attention can depend on features outside that crop. Do not change the reader's context, traversal or visual budget while labelling the treatment allocation-only. If a layer cannot be faithfully tiled, park the treatment instead of silently approximating it.

Use peak simultaneous weights/activations/state/queues/scratch/runtime, not a sum of unrelated peaks. Include render, source I/O, regeneration, model loading, expansion and reconciliation costs. Record process and accelerator scopes; shared-memory counters may overlap and allocator retention may prevent RSS from falling.

## 4. EXP-051: visual representation lifetime

**ID:** `EXP-051-visual-buffer-lifetime`  
**Hypothesis:** Reusing one profiled visual temporary reduces local peak memory without changing context, critical reading quality or useful latency.

Prerequisites: independent source/geometry fixtures; a fixed available owned reader or separately approved initialization; actual allocation/time instrumentation. Freeze weights, precision, prompt, decoding/output cap, page/crop geometry and effective visual-token budget.

1. Attribute the baseline peak to render, feature, decoder/state, reconciliation and runtime allocations.
2. Change one unnecessary copy or temporary lifetime; wait for all asynchronous consumers before reuse.
3. Compare structured output, critical Indic marks/fields, cell ownership, provenance and runtime against the fixed control under declared numerical tolerances.
4. Study cached render/feature regeneration in a separate subtrial. Cache identity must bind source revision, transform, render settings, model/precision/configuration and scope; reject stale or cancelled results.

Reuse EXP-050's independently labelled visual fixtures but do not rerun its resolution/token-budget intervention inside this comparison. Use EXP-035/042 for any subsequent bounded recovery. Candidate reranking cannot recover a reading absent from candidates, and an evicted feature cache is useful only if permitted source access can regenerate what is required.

## 5. EXP-052: fixed-representation packed operators

**ID:** `EXP-052-packed-tile-execution`  
**Hypothesis:** When measured expansion/weight traffic is material, bounded tile-local expansion or compatible integer/lookup execution reduces complete device cost.

Freeze quantized weights, scales, shapes, inputs and reader policy. First compare a packed operator with the expanded reference for the same representation. Different bit widths, QAT, model capacity and visual token budgets are separate experiments.

Measure packed/metadata bytes, expanded copies, scratch or lookup tables, initialization, memory traffic where measurable, operator parity, critical reading errors and full p50/p95 latency. ASR/LLM results do not predict visual layer behavior. A smaller file is not compact execution; unpacking and table overhead may make the result worse.

Implement only after profiling identifies a bottleneck and an owned compatible operator is available. Existing precision/control cards remain authoritative; no custom-kernel project or lower-bit training is required for first delivery.

## 6. Evidence retention, checkpoints and product authority

Keep inference buffer reuse, durable job recovery, training checkpoint publication and product edit approval distinct. A serialized aKritiDoc observation is not ground truth or permission to destroy supporting evidence.

For long documents or selective crops, bound resident pages/features/queues while retaining source identity and access. A user deletion, unavailable source or changed revision invalidates dependent work; return explicit unavailable/stale/uncertain outcomes rather than a guessed correction. Bounded working RAM does not imply constant document storage.

No per-crop disk journal is required merely to reuse an in-memory buffer. Optional crash recovery has a separately specified durability/privacy/I/O contract. Training on authorized Colab follows [complete-state resumable publication](akriti-colab-resumable-experiment-workflow.md), not the live buffer lifecycle. Neither approves LibreOffice edits; preview, permissions, cancellation and undo remain product-owned.

## 7. Chronological plan and promotion

1. Preserve existing source/aKritiDoc mechanics and independently labelled fixtures; develop VLM and complementary CPU controls in parallel.
2. Profile the fixed available reader, with actual source/render transforms and process/accelerator scopes.
3. Propose EXP-051 for one measured temporary/copy. Study visual-allocation changes separately under EXP-050.
4. Propose EXP-052 only if packed expansion or weight traffic is significant. Keep numerical and source-fidelity checks separate from file-size claims.
5. Reuse bounded reread/calibration controls and test stale/cancelled/unavailable source before product promotion. Independent visual verification remains separate from acoustic verification.

Proposed mechanics budget per condition: at most 12 eligible pages, one declared device, 30 minutes and a predeclared memory ceiling; no training or download. This is a planning cap, not execution permission or proof that the reader fits. Stop at the first cap and report partial/incomplete results. Cold-start and sustained-device work need separately declared budgets.

Before execution freeze critical-error and latency tolerances, grouped development/calibration/sealed splits and the acceptance denominator. Compare code-point/grapheme/critical-field fidelity, table/reading-order/geometry errors, review coverage, p95 time, peak simultaneous memory and cancellation. A small pilot or interval covering zero is not safety/equivalence evidence. Require a second independent source slice before promotion.

These are experiments within an owned evidence-preserving local runtime, not novel inventions by assertion. A contribution needs measured advantage over strong fixed controls and a separate prior-art review. No implementation, run, artifact approval or performance claim is delivered by this document.
