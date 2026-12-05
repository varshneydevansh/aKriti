# The Open-Source Projects

One page each. Read these before anything else.

| Project | Page | In one line |
|---|---|---|
| aKriti | [akriti.md](akriti.md) | reads Indian documents and images with pixel grounding and deterministic verification (**built first**) |
| Shruti | [shruti.md](shruti.md) | Indic dictation, natural TTS, and full-duplex voice mode |
| DOKEY | [dokey.md](dokey.md) | private downstream app consuming `lipi-core` and `aKriti` (parked) |

Motto: **Account for every bit.** All projects share one idea: a neural model does the heavy perception work, and a small deterministic Rust core (`lipi-core`) verifies the result.

The shared deterministic core lives in the `lipi` repository. Private downstream product specs stay outside this public repository.
