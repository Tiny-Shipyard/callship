![Callship: meeting copilot](cover.png)

# Callship

A desktop copilot for work calls and practice interviews. It listens to the talk, sees your screen and, when you turn it on, the page open in Chrome, and shows what to say in a small window on top of everything. When you stop, it writes the talk up: what was decided, who does what and what is still open. If the call is open in Chrome, the transcript shows who said what. After a practice interview you get a review of your answers instead.

This repository holds the installers and updates.

## Download

Get the [latest release](https://github.com/Tiny-Shipyard/callship/releases/latest).

| System                                     | File        |
| ------------------------------------------ | ----------- |
| macOS 15 or later, Apple silicon and Intel | `…-mac.dmg` |

There is no version for Windows or Ubuntu yet. On Intel Macs the app is new: so far it has been tested only in emulation, not on a real Intel Mac.

## Requirements

- A Claude or ChatGPT subscription and its command-line tool, Claude Code or Codex. A local model in Ollama works too
- For speech, a Whisper model that the app downloads and runs on your Mac, or your own ElevenLabs key
- Google Chrome, if you want it to read the page you have open or to show who is speaking on a call. You add a small Callship extension once, and the app shows how

## Install

Open the `.dmg` and drag Callship to Applications. Don't run it from the disk image: it can't update itself there. macOS asks for the microphone, the computer's sound and screen recording when the app first needs them.

## Updates

The app looks for a new version when it starts and every hour, and downloads it in the background, but never during a talk. It installs the update when you close the app, or right away if you click **Update** at the bottom of the menu. To check by hand, click the version number there.

## Where your data goes

- Recordings, transcripts and settings stay on your Mac
- What was said, the names of the people who said it, the screenshots and the text and code of the open page go to the model you chose. With Ollama they stay on your Mac
- The sound stays on your Mac with Whisper. With ElevenLabs it goes to them

Recording a call may need everyone's consent where you live, so tell people before you start.
