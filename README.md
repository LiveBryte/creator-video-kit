# Creator Video Kit

Turn a phone video into a finished, ready-to-post short with Claude or Codex. The kit cuts the pauses, adds a hook and captions, checks what you said against simple posting rules (and your own brand rules, if you set them up), and saves the finished video in **Finished Videos** on your Desktop.

It's free and runs on your own computer: ffmpeg, whisper.cpp, Python and the Montserrat font. Nothing is uploaded anywhere.

## What it makes

- **Talking head ("yap"):** you talk to the camera. Every pause is cut, a hook sits on top for 3 seconds, captions run underneath.
- **Voiceover:** your voice over clips, changing shots every 2-3 seconds. Can open on your face.
- **Montage:** 8-15 quick clips with one line of text. Silent, so you add a trending sound in the app.

## Set up in Claude

You need the Claude desktop app with a paid plan. Open the **Code** tab, start a new chat, and paste the message from [the Claude setup page](https://claude.ai/artifact/FKp2ennZZJN5eWYy1pVUpA) (or [SETUP-PROMPT.md](SETUP-PROMPT.md)). Claude installs everything (about 10 minutes, mostly one big download). Then quit and reopen Claude, start a new chat, and type **check my kit**.

## Set up in Codex

Open Codex in the ChatGPT desktop app on Windows or Mac. Start a local chat and paste the message from [the Codex setup page](https://claude.ai/artifact/JCR5LX2iTXcJCCX3REgGbW) (or [SETUP-PROMPT-CODEX.md](SETUP-PROMPT-CODEX.md)). When it's done, quit and reopen the app, start a new local chat, and type **check my kit**.

### For Claude and Codex

When someone supplies this repository and asks for setup, follow SETUP-PROMPT.md (Claude) or SETUP-PROMPT-CODEX.md (Codex). If they only supplied the URL, ask whether they want to install the kit before running the installer.

## Using it

- Drag in a video and say **make this ready to post**.
- Say **set up my brand** once if you want every video checked against your own brand, product or rules. It also learns names it keeps spelling wrong.
- Say **update my kit** to get the newest version.

Your brand file lives in `~/.creator-video-kit/my-brand.md`, outside the kit, so updates never erase it.

## Requirements

- **Windows 10 or 11:** tested.
- **Mac:** needs an Apple-chip Mac (M1 or newer) on macOS 15 or newer. Not yet tested on a real Mac.
- A paid Claude or ChatGPT plan.

## For maintainers

Raise `version` in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` together on every release. Claude keeps a saved copy of each version, so it won't load changes released under the same version number.

The kit is not a lawyer. The posting rules catch common risky lines; anyone running paid ads for a regulated product should have their claims checked properly.
