# ScriptFix AI

English | [한국어](README.ko.md)

[![npm](https://img.shields.io/npm/v/scriptfix)](https://www.npmjs.com/package/scriptfix)

**Let AI edit your script, then keep only the sentences you like. Your original stays as it is.**

![Applying only the AI fixes you pick](images/ai.png)

![Two versions lined up sentence by sentence](images/compare.png)

**Try it before installing** → [Use it in your browser](https://scriptfix.tooravel.com). Bring your own Claude, ChatGPT, or Gemini API key for the AI; comparing two drafts needs no key (a sample script is included).

## What it does

- Paste one script and have AI edit it — built-in prompts for spelling and grammar, natural wording, tightening, read-aloud flow, fact check, and hook check, or write your own
- See exactly what the AI changed, sentence by sentence, and apply only the changes you pick. Your original text is kept as you entered it
- Have another version, from a different AI or a colleague? Put it on the right to line the two up sentence by sentence and pick the better one
- Use your Claude subscription (local version), or your own Claude, ChatGPT, or Gemini API key

## Install

1. **Node.js 20 or later** — download the LTS version from [nodejs.org](https://nodejs.org).
2. **Claude Code** (only for the AI column) — install it by following the [Claude Code docs](https://code.claude.com/docs), then run `claude` once in a terminal and sign in with your **Claude subscription account** (Pro, Max, …). If you can chat in `claude`, you're ready.
   Not needed if you only compare and edit two drafts.

## Run

Open a terminal — **Terminal** on macOS, **Command Prompt** on Windows (search for `cmd` in the Start menu) — and enter:

```sh
npx scriptfix@latest
```

- The first time, it asks `Ok to proceed? (y)` — press `y`, then Enter.
- Your browser opens `http://127.0.0.1:4517/`. Pick **Claude** in the AI column, and in Settings set **Claude connection** to **My subscription** to run on your subscription — no separate API charges. Change the display language in Settings (English | 한국어).
- **To stop**: press `Ctrl+C` in that terminal (or close the terminal window).
- Always include `@latest` — without it, an older copy you downloaded before may run.

### Troubleshooting

- **`npx` is blocked in Windows PowerShell** (an error saying scripts cannot be run) → run it from Command Prompt (`cmd`) instead.
- **Another program is using port 4517** → use another port, e.g. `npx scriptfix@latest --port 4600`. Saved projects are kept separately for each port.
- **The AI column says it can't find the `claude` command** → install Claude Code, open a new terminal, and run again.
- **Claude (My subscription) is billed as API usage** → Claude Code is signed in with an API key. In `claude`, run `/logout`, then sign in again with your subscription account.

More options: [npm package page](https://www.npmjs.com/package/scriptfix)

## Privacy

Your scripts and API keys go only from your browser (or your computer, for the local version) to the AI you choose — Anthropic, OpenAI, or Google. Nothing is sent to ScriptFix servers.

## Questions and bugs

Please open an [issue](https://github.com/japing81/scriptfix/issues). Changes are listed in [Releases](https://github.com/japing81/scriptfix/releases).

---

This repository has no source code (closed source). Claude is a trademark of Anthropic, ChatGPT of OpenAI, and Gemini of Google. ScriptFix AI isn’t made by, affiliated with, or endorsed by any of them. © Tooravel. All rights reserved. Use is subject to the [Terms of Use](https://scriptfix.tooravel.com/terms).
