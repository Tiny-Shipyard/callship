![Callship: meeting copilot](cover.png)

# Callship

A desktop copilot for work calls and practice interviews. It listens to the talk, sees your screen and, when you turn it on, the page open in Chrome, and shows what to say in a small window on top of everything. When you stop, it writes the talk up: what was decided, who does what and what is still open. If the call is open in Chrome, the transcript shows who said what. After a practice interview you get a review of your answers instead.

This repository holds the installers and updates.

## Download

Get the [latest release](https://github.com/Tiny-Shipyard/callship/releases/latest).

| System                                     | File                  |
| ------------------------------------------ | --------------------- |
| macOS 15 or later, Apple silicon and Intel | `…-mac.dmg`           |
| Windows 10 (22H2) or 11, 64-bit            | `…-windows-setup.exe` |
| Ubuntu 24.04 or later, 64-bit              | `…-ubuntu.deb`        |

The versions for Windows and Ubuntu are the first ones, and nobody has tried them on a real computer yet, so expect bugs. The Ubuntu one can't see your screen yet. On Intel Macs the app is new too: so far it has been tested only in emulation, not on a real Intel Mac.

## Requirements

- A Claude or ChatGPT subscription and its command-line tool, Claude Code or Codex. A local model in Ollama works too
- For speech, a Whisper model that the app downloads and runs on your computer, or your own ElevenLabs key. On Ubuntu only ElevenLabs works for now
- Google Chrome, if you want it to read the page you have open or to show who is speaking on a call. You add a small Callship extension once, and the app shows how

## Install

**macOS.** Open the `.dmg` and drag Callship to Applications. Don't run it from the disk image: it can't update itself there. macOS asks for the microphone, the computer's sound and screen recording when the app first needs them.

**Windows.** Run the installer. It isn't signed: if Windows warns about an unknown publisher, click **More info**, then **Run anyway**. On Windows N, install Microsoft's free Media Feature Pack first.

**Ubuntu.** Open a terminal in the folder with the file and run `sudo apt install ./` followed by the file name.

## Updates

The app looks for a new version when it starts and every hour, and downloads it in the background, but never during a talk. On a Mac it installs the update when you close the app, or right away if you click **Update** at the bottom of the menu. On Windows it installs only when you click **Update**. The Ubuntu version doesn't update itself: download the new one here. To check by hand, click the version number there.

## Where your data goes

- Recordings, transcripts and settings stay on your computer
- What was said, the names of the people who said it, the screenshots and the text and code of the open page go to the model you chose. With Ollama they stay on your computer
- The sound stays on your computer with Whisper. With ElevenLabs it goes to them

Recording a call may need everyone's consent where you live, so tell people before you start.
