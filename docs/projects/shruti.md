# Shruti / Bolio (Pointer Stub)

**Single Source of Truth:** [`Shruti/docs/BLUEPRINT_2026_11.md`](../../../Shruti/docs/BLUEPRINT_2026_11.md) (see §9 for reconciled 2026-12 architecture)
**Repository Visibility:** Open Source (Apache-2.0, `Shruti`)
**Licensing & Lineage:** [`Shruti/docs/OWNERSHIP_AND_LICENSING.md`](../../../Shruti/docs/OWNERSHIP_AND_LICENSING.md)

Shruti is our open-source, multi-tier speech foundation family (STT, TTS, and native 7.5 Hz full-duplex S2S) for Hindi, English, Hinglish, and all 22 scheduled Indian languages, with **Bolio** as its consumer desktop/edge product. Lane 2A deterministic dictation + 15-minute personal LoRA ships first (after `aKriti` VLM foundation), followed by Lane 2B full-duplex over a 24 kHz PBFDAF echo-cancelled bus with an Apache-2.0 System-One Jev decision head and hard courtroom compliance gates.

See [START-HERE.md](../START-HERE.md) for cross-project build order and [credits.md](../credits.md) for upstream research attributions.
