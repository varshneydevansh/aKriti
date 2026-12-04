# DOKEY (Pointer Stub)

**Single Source of Truth:** [`dokey/docs/design-v0.md`](../../../dokey/docs/design-v0.md)
**Repository Visibility:** Private / Proprietary (`dokey`)
**Shared Core:** Public open-source `lipi` (`bahi` log + deterministic Rust receipts)

DOKEY is a flatmate matcher and signed mutual-agreement app for India built in Rust. It ships **text/tap-first** in v1 (never blocked on Shruti or aKriti) using Sinkhorn–Knopp optimal-transport matching outside Zone 1 and offline Aadhaar QR verification with pinned UIDAI cert hashes. Shruti (Hinglish voice onboarding, D8.1) and aKriti (lease/bill reading, D8.2) plug in at v1.1 behind `ShrutiTranscript` and `aKritiDoc`.

See [START-HERE.md](../START-HERE.md) for cross-project build order and `dokey/docs/design-v0.md` for the full specification.
