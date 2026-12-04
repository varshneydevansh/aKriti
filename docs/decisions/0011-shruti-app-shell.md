# 0011: How Shruti reaches the user: app, input method, or both

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/shruti-app-shell/

## The question
How does dictated text get from Shruti into the program the user is working in, on Mac, Windows, Linux, Android and iOS? Where do the three text states live (tentative: may still change; settling: likely to stay; committed: never changes), and where does the user fix a wrong word?

## The options
Terms: an **input method** is the operating-system part that turns keys into text (a Hindi keyboard is one); it can show underlined **composition text** that is not final yet. A **shell** is the small native program that owns the microphone, the hotkey and a window. The **strip** is a small window of our own. The **engine** is all Shruti logic in Rust: a local service on desktops, linked into the app on phones. (est.) = estimate.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. Ordinary app with a hotkey** (advocate 1) | unsettled text never enters another program; no logout, no code inside other programs; lightest install | cannot type into other apps on Android, iOS or GNOME Wayland; words appear away from the caret; Windows administrator windows drop text silently | three desktops: 4 weeks claimed, 8–10 after cross-examination |
| **B. Input method on all five** (advocate 2) | words appear at the caret; the only allowed route on Android, iOS and Wayland; no Accessibility permission | on Windows our code loads inside every program (Microsoft's sample: 510 KB of C++, 83 files); an iOS keyboard cannot use the microphone; composition differs per program, so it cannot be replayed | 3 months claimed, 5–6 after cross-examination |
| **C. One service, shells that declare what they can do** (advocate 3) | logic written once; an input method only where a gate is met; one replay tests every shell | three capability flags give eight behaviours and two repair screens; its 20% gate is invented; assumes a Linux court laptop | 5.5 weeks claimed, 10–12 after cross-examination |
| **D. LibreOffice and our own editor only** (cross-examination) | no insertion risk; microphone is the only permission; Devansh maintains the host | no dictation into a terminal, browser or chat, which is Devansh's daily use; nothing on phones outside our app; the question returns later | 4–5 weeks (est.) |
| **E. One engine, one strip, committed text crosses by a fixed route per system** (chosen) | one model of the three states and one repair screen; no flags, no gates; our code never runs inside another program | words appear in the strip, not at the caret; six shells in the end; typed Devanagari on the Mac is untested | Mac 3 weeks; all five shells about 12 (est.) |

## Decision
**E.** On every system, tentative and settling words live only in Shruti's own strip, where all repair happens; only committed text crosses into another program, once, by the route below. No shell uses composition text.

| System | Shell | How committed text crosses | Permissions | Out of reach |
|---|---|---|---|---|
| macOS | menu-bar app, hotkey, strip | typed Unicode key events; paste only in programs that fail the typing test | microphone, Accessibility | none known |
| Windows | tray app, hotkey, strip | typed Unicode (`SendInput` with `KEYEVENTF_UNICODE`) | microphone | windows run as administrator: text stays in the strip |
| Linux | IBus engine plus strip | the engine's commit call | microphone; engine installed once | none known |
| Android | input method whose keyboard area is the strip | `commitText` only | microphone; enabled once in Settings | type-to-fix inside other apps |
| iOS | app with its own editor | copy or share sheet | microphone | typing into other apps |
| LibreOffice, any desktop | none: Writer calls the engine (S4.14) | Writer's own insert; late fixes as tracked changes | microphone | nothing |

- **Safe insertion, every shell:** note the target field when dictation starts; before each crossing check it is still in front, else hold the text in the strip; refuse password fields; each commit number crosses at most once and the shell answers inserted, held or refused; the clipboard is used only in the named fallback, then restored.
- **Type-to-fix:** the strip takes the keys (hotkey to enter, Enter to commit). The engine matches typed letters against the alternatives it stored, in either script: `va` finds वार्ष्णेय. Words commit at a pause or on Enter, so most repair happens before anything crosses. After commit: select the word, press the hotkey, and the replacement is typed over the selection. On Android inside other apps the input method is the keyboard, so repair there is tap an alternative or say it again.

Why:
- **No one shell kind fits five systems, and input methods are worst where we are weakest.** An iOS keyboard has "no access to the device microphone" (Apple). A Windows input method is a library inside every program; Microsoft's sample is about ten times brief 2's 1,200 lines and would be `unsafe` code (Art. 12). A Mac one needs a logout to install (Apple engineer, June 2026). Android and Wayland allow nothing else, so there the input method is a pipe for committed text only.
- **Hearing will be poor, so repair decides.** 0014 expects 22–35% word error on Devansh's speech at month 3: about one word in four repaired. One repair screen of ours replays byte for byte (Art. 22). Composition text does not: on focus loss one terminal drops Korean and keeps Japanese, and Chromium ends compositions itself and doubles text (brief 1, second-hand).
- **One model, no flags.** Every shell does four things: capture sound, draw the strip, forward keys, insert a commit. "Committed text never changes" (S4.1) holds because no shell edits another program's text. Budget: 900 lines a shell, no script knowledge; the engine cuts text between aksharas (written syllables).
- **Only one shell is owed this year.** Nothing ships before our model passes the month-3 check (lipi ADR-0004, 0014). The Mac shell is about 3 weeks (est.); five input methods are 5–6 months (cross-examination).

## What we give up
- **Words at the caret.** Unsettled words show in the strip and the eyes travel. Spec §4.3's "Shruti as a system input method" and evidence card A1 stop being the plan.
- **Reach on phones.** No dictation into other iPhone apps. On Android, type-to-fix works only in Shruti's own editor.
- **Clean permissions and full cover on desktops.** The Mac needs Accessibility as well as the microphone. Windows administrator windows, and any program that ignores typed Unicode, get no text.

## What would change this decision
- **The first step's 20-program test.** Input method correct in 18 or more of 20 and repair at least 20% faster per error than the strip: the Mac moves to composition text and Android follows. Typed insertion correct in under 18 of 20: paste becomes the Mac default; paste also under 18: an input method used as a commit pipe.
- **A shell passes 900 lines, needs script knowledge, or differs on replay.** The split is wrong; reopen.
- **The five-user week (S4.15).** More than one dictation in five wanted inside another iPhone app: build the iOS keyboard (the user hops to our app to speak; needs Full Access). More than one in five blocked by a Windows administrator window: test a Windows speech text service, a class separate from keyboards (unchecked on Windows 10 and 11).

## First step
One experiment, five days, on the Mac, with no model. Take 30 minutes of text you typed and replay it as a stream of words with 25% and 35% wrong, the right word among the alternatives 90% and 70% of the time. Two throwaway shells of about 300 lines each: a strip that types Unicode, and an InputMethodKit engine with composition text. Twenty programs (Writer, Calc, VS Code, Terminal, Chrome, Slack, Notes and others), with conjuncts (ष्ण) and nukta (ज़). Record correct insertions out of 20, seconds per repaired error, and focus failures. If neither beats retyping at 70%, fix hearing before any shell.

## Touches
- **0006 languages:** depends on it (Swift and Kotlin as thin shells). Needs no C++ exception; option B would have.
- **0007, 0008:** independent. Shells sign nothing and open no network connection, so the audited-Rust-cryptography problem does not arise. Receipts are hashed in the engine.
- **0009 screens:** agrees: the strip is native; settings, vocabulary and history are HTML. Live dictation sits behind its Host, Origin and token check.
- **0014 own model:** no shell is built before its month-3 check passes. The first step needs only typed text.
- **Reference laptop (Art. 23):** 0006 assumes Windows; 0009 names Ubuntu MATE 18.04. The court desk is covered either way through Writer (S4.14). Name it before the Windows or Linux shell.
- **Art. 20:** linking the system's `libibus` needs a ruling, or our own D-Bus client of about 500 lines (est.).
- **Interfaces (unwritten):** shells use its endpoints, not a new wire format. It must carry segment id, state, alternatives, a commit number and the shell's answer.
- **Deployment (unwritten):** Apple Developer ID, a Windows signing certificate and Play's rule of 12 testers for 14 days are unpriced.
- **Roadmap:** S4.13 becomes "menu bar, hotkey, strip, typed insert". Shell order: Mac, Writer, Android, then Windows or Linux, iOS last.
