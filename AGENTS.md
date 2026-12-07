# Guide for agents working in `aKriti`

Read first: `../lipi/CONSTITUTION.md`, `docs/START-HERE.md`, and `docs/projects/akriti.md`.

## Locked boundaries
- **Primary backbone:** `Qwen4-35B-A3B` (Apache-2.0, local via ISTA-DASLab GSQ-RCO GGUFs or Magnitude NVMe streaming). `Shruti` supplies the speech front end.
- **Core Delta-X:** Borrowed models may propose in Zone 2; only our deterministic Rust checker (`lipi-core`, Zone 1, score `Pramana` / `score_bp`) accepts and signs claims. `Kriti` is the Zone 2 reasoning layer.
- **Dependencies & licences:** Permissive open weights only (`Apache-2.0`, `MIT`, `OpenMDW-1.1`) where strictly needed; record separate `weights_licence` and `data_licence` in `ModelManifest`; **no GPL runtimes**; **no diffusion SR** on evidence.
- **No unapproved runs:** Do not start paid cloud jobs, long training runs, or multi-GB model downloads without explicit user approval.
- **Do not treat `docs/archive/` as active specs.** Cite outside ideas in `docs/credits.md` before use.
