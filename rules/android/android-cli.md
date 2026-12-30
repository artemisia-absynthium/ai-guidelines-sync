---
description: Where Google's `android` command-line tool covers an operation — official docs, Compose previews, device screen and input, install and run, emulators, a running Android Studio — it is the tool used, before raw adb, the emulator binary or a web search
---

# The `android` CLI Comes First for What It Covers

Google ships a command-line tool, `android`, made for agents working on Android projects. When it is
installed (`whence -w android`, `android --version`), an operation it covers goes through it; `adb`, the
SDK's `emulator` binary, a documentation mirror or a web search cover only what it does not. Its own
help is the reference: `android --help` lists the commands, `android <command> --help` their options.
Read it at use time, never from memory: the tool updates itself and its commands change.

What it covered when this rule was written (version 1.1, from its own help):

| Need | Command |
|---|---|
| Official Android documentation, current | `android docs search "<words>"`, then `android docs fetch kb://…` |
| A Compose `@Preview` as an image, with no device and no IDE | `android preview list`, `android preview render` |
| The screen of a device or emulator, and its layout tree | `android screen capture`, `android layout` |
| Gestures and key events on a device | `android input` |
| Install, deploy and launch | `android install`, `android run` |
| Virtual devices | `android emulator list`, `start`, `stop`, `create` |
| SDK packages | `android sdk` |
| A running Android Studio: analyze a file, find usages, look up versions | `android studio check`, `android studio analyze-file <path>` |

- **Documentation.** `android docs` reads Google's own knowledge base, so it is an official source
  (`workflow/terminology.md`, level 1). A third-party mirror of the same pages can be a snapshot behind
  it: when the two disagree, this one is current.
- **Rendered UI.** A screen changed in code is rendered with `android preview render` before it is
  reported, when the project has previews for it: a green build does not show a layout.
- **IDE inspections.** `android studio analyze-file` asks the running IDE for what the compiler and
  lint do not report. Every source file a change touched goes through it before the commit, and a
  WARNING or ERROR it reports is treated as a compiler warning is (`workflow/warnings.md`); a brief
  to an agent that writes code carries this step. `android studio check` says whether an instance
  is running and which projects it has ready; with none, open the IDE on the project and wait until
  `check` reports it ready. Two measured behaviours of `analyze-file` (version 1.1):
  - The first call after a file changed on disk can read the IDE's old copy, and so can a second
    one fired at once. After an edit: call it, wait a few seconds, call it again, and check that the
    reported line holds what the message names.
  - It prints each kind of message once per file. A file is inspected again after each fix until
    it comes back clean, and a count across files understates repeats.
  A WARNING that is a false positive is suppressed on its statement, with its reason
  (`workflow/warnings.md`), by the inspection's own name. The name is the file name under
  `inspectionDescriptions` in the IDE's plugin archives (the Kotlin plugin's names often differ from
  the Java ones), and it is confirmed by the warning going away. An INFO is a suggestion and is
  never suppressed.
- **Not covered** stays where it was: log reading, shell commands on the device, package queries
  (`adb logcat`, `adb shell …`). Say which tool was used when it matters to the result.
- An `android` command that errors while its backend is there is diagnosed, not bypassed
  (`workflow/tool-fallback-discipline.md`).

**Why:** a session drove two emulators and read documentation for hours with raw `adb`, the emulator
binary and a documentation mirror, while the installed `android` tool was never looked at. The mirror's
copy of a setup guide was an older revision that lacked a manifest entry the current guide requires;
`android docs` returned the current one. Screens were reported as "not rendered" though the tool
renders previews without a device, and an IDE inspection pass had been dropped as impossible though
the tool reaches a running IDE.
