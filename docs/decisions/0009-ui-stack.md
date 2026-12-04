# 0009: How the screens are built

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/ui-stack/

## The question
What should the six Vinti screens, the aKriti workbench and the Shruti app be built with? They must answer within 400 ms, draw and type Devanagari correctly, run on an old court laptop and a cheap Android phone, and stay small enough for one person.

## The options
Terms used below:
- **Loopback**: the address 127.0.0.1, one program talking to another on the same machine.
- **Fragment**: a piece of HTML that replaces one element of a page.
- **Web view**: the browser component built into an operating system. **Shell**: a small native program that hosts one.
- **Wasm**: WebAssembly, the compiled form a browser runs. **Conjunct**: joined consonants, such as त्य.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. TypeScript screens, own 300-line framework, Tauri shell** (advocate 1) | the browser shapes and types Devanagari; hover needs no request; same code on the verify page | Tauri 2.12 locks 538 packages of other people's code; Tauri 2 does not install on Ubuntu 18.04 or 20.04; 5,100 lines outside every Rust lint | 10 weeks (cross-examiner; the brief said 7): framework, type generator, three shells |
| **B. Native Rust windows drawn by Slint** (advocate 2) | no browser, one process; one pinned text engine; hover about 25 ms (est.) | a whole toolkit and a fourth language (`.slint`) inside our binary; no Devanagari without a GPU, by its own docs; the verify page, eSign and printing still need the web | 9 weeks plus accessibility and printing; two screen stacks |
| **C. Rust renders HTML, plus our own small script** (advocate 3) | needs no exemption from constraint 1; screen logic is Rust, under the existing lints and replay; the court laptop's own browser runs it | script grows as review and dictation arrive; slow if the service is on another machine; text from a filing must be escaped on every path | about 3,500 lines, 8–9 weeks (advocate's estimate, unverified) |
| **D. C's screens in our own shell with no port** (cross-examination) | no port, token or cleartext rule; a window of our own | five shells of about 300 lines each (est.); the port stays anyway for LibreOffice; a second request path to test | C plus about 1,500 lines |

## Decision
**C, in a browser tab:** each screen is a Rust function in the product's own service that returns HTML, with at most 600 lines of our own plain JavaScript, shown by the installed browser over loopback on laptops, by a Kotlin or Swift web-view shell on phones, and by the same Rust built to Wasm on the public verify page.

- **Constraint 1 needs no exemption.** Tauri locks 538 packages (confirmed in cross-examination); Slint is another project's drawing engine. 0007 already treats the browser as borrowed like the operating system. No npm, no TypeScript, no build step.
- **It is the only option that runs on the court laptop as found.** Courts hand out e-Committee Ubuntu MATE 18.04 and 20.04. Tauri 2 needs a library first packaged in 22.04. Slint's docs call its no-GPU renderer "limited to western scripts". The laptop's Firefox (113 at newest) shapes with HarfBuzz, as LibreOffice does, and prints. Typing with court keyboard layouts is untested; the first step tests it.
- **Logic stays in one language.** A screen is a function from a struct to bytes, so clippy, Art. 9–12 and replay (Art. 22) cover it. Script is two files, fragment swap and the page viewer, 600 lines together, checked in CI. Advocate 1's 5,100 TypeScript lines have no such cover.
- **400 ms, on paper only.** Hover makes no request: 2,000 boxes at 12 bytes are 24 KB in memory. A click is one loopback trip (under 5 ms, est.) and one fragment to parse (10–50 ms, unverified). It holds only when the service runs on the same desk, so that becomes a rule.

## What we give up
- **A pinned drawing engine.** The browser is whatever the machine has, from Firefox 113 up. We test the HTML bytes; we cannot test the final pixels on every machine.
- **Text that is safe by default.** A filing can contain `<script>`. Every string passes through one `Html` type that escapes it, a response header forbids inline script, and a test feeds hostile strings to every screen. One missed escape is a hole.
- **A window of our own.** The screen is a tab with an address bar. A local port stays open, so the service checks Host, Origin and a per-launch token on every request (about 40 lines), for good.

## What would change this decision
- **The first step fails in Firefox 113 on the 18.04 image:** any of 500 conjuncts drawn wrong, Inscript or Remington typing broken, or hover over 50 ms at the 95th percentile. Then Art. 23 names a newer browser as the floor. If none installs there, Slint gets its two-day test and Devansh rules on constraint 1.
- **Script passes 600 lines, or holds state the service lacks, after A6.2.** Then screens take advocate 1's design without Tauri: the service sends JSON and our own small JavaScript framework draws it.
- **On the Android phone the web view refuses loopback, or first paint passes 400 ms.** Then the phone shell hands each request straight to Rust with no port (option D), on the phone only.

## First step
One experiment, five days, its card committed before the run. Build roadmap A1.2 once, this way: a page image, 2,000 boxes, a hover card, one Hindi text field, one printed page. Try the boxes first as plain positioned elements, then on a canvas; keep whichever passes with fewer script lines. Run it in an Ubuntu MATE 18.04 virtual machine (2 cores, 4 GB, no GPU, Firefox 113) and an Android API 26 emulator. Record: starts or not; 500 conjuncts against HarfBuzz reference images; typing through ibus; hover and click-to-paint at the 95th percentile (limits 50 and 200 ms); script lines. Pass-or-fail facts carry to real machines; milliseconds do not.

## Touches
- **0006 Languages:** depends on it (JavaScript only draws; Swift and Kotlin only as shells). TypeScript stays out. The Tauri pick in `evidence/research-compute-efficiency.md` §5.3 is withdrawn.
- **0007 Niyam:** depends on its Wasm build for the verify page. That file now links the kernel and the page's view function; it is still never hashed.
- **0008 and the open cryptography problem:** screens add no cryptography. Loopback needs no TLS: 127.0.0.1 is a secure context (W3C Secure Contexts §3.1). Keys and DSC tokens stay in the service. Firefox 113 has no browser Ed25519, so the verify page has one path everywhere: the audited Rust verifier as Wasm. That verifier and SHA-256 must build to 32-bit Wasm with no C code; a package that needs C is out.
- **Deployment:** every desk runs its own service. A desk is a device with its own key (0008), not a Panch node. The node is reached in the background, and the screen shows sent and co-signed as progress.
- **Shruti app shell:** hotkey, floating panel, microphone and typing into other windows belong to the native shell, decided there. Only settings, vocabulary and history are HTML.
- **Judge's desk (V9.5):** the order is written in LibreOffice Writer through S4.14. We build no rich-text editor.
- **Interfaces:** the JSON API stays for outside callers such as LibreOffice. Screens do not use it, so no type generator is needed.
- **Constitution:** Art. 19 gains two budgets, `lipi-html` 150 lines and script 600. Art. 23 names Firefox 113 as the browser floor.
