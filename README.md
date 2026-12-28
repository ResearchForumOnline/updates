# TalkToAi release history

Find out what changed, which download applies to your device and how to try a feature. The [changelog](CHANGELOG.md) keeps the newest entries first. Each app publishes its own downloads.

[First local chat](https://talktoai.org/first-run/) · [Project hub](https://github.com/ResearchForumOnline/ZEROtalktoai) · [Downloads](https://talktoai.org/downloads/) · [Support](https://talktoai.org/support/)

## December 2026

| Release | What to try |
| --- | --- |
| [TalkToAi Code 9.9.3](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/tag/v9.9.3) | In AI Person, choose **Type and listen**. Ask “Who are you?” then “What can you do?” Try **Replay** or test PC Pilot on the [practice slate](https://talktoai.org/talktoai-code/practice/). |
| [Agent Zero for Android 1.10](https://github.com/ResearchForumOnline/talktoai-code-android/releases/tag/v1.10-android) | If a local reply starts with “I’m Agent Zero.” four times, the app keeps one copy and shows a notice. You can still ask for repetition. |
| [ZERO ONE Desktop 8.8.0](https://github.com/ResearchForumOnline/ZERO-ONE-Desktop/releases/tag/v8.8.0) | Press **Ctrl+K** or **⌘K** and type **pilot browser** to find Browser Pilot. Search for **V 14** in the local workspace to inspect a word. |
| [ZERO ONE Mobile 0.7.0](https://github.com/ResearchForumOnline/ZERO-ONE-Mobile/releases/tag/v0.7.0) | Search **Apps** for **Fit3 voice**. In **Tools**, open **Compare signed weights** and choose **Try cancellation**. [Open the web app](https://talktoai.org/ZeroOne/app/). |
| [ZChip Auto 0.3.3](https://github.com/ResearchForumOnline/ZChip/releases/tag/v0.3.3) | Choose **Check models** to request a full pass. If the CPU is busy, the monitor explains the wait. |
| [OpenZero 7.5.1](https://github.com/ResearchForumOnline/OpenZero/releases/tag/v7.5.1) | Check the packaged skill catalog for **Voice**. In long local Ollama chats, OpenZero keeps recent exchanges together and reports how many older turns it omitted. |
| [ZMath Code 0.1.12](https://github.com/ResearchForumOnline/ZMath-Code/releases/tag/v0.1.12) | Use `emit-host` to generate a module for Go, Python, JavaScript or Kotlin. All four accept read-only integer vectors. |
| [FrontDeskAgent 0.3.1](https://github.com/ResearchForumOnline/FrontDeskAgent/releases/tag/v0.3.1) | Ask for two appointment times. The receptionist can condense accidental repeats in one answer while keeping different times and follow-up questions. |

### Preview and source tools

- [Quantumfied 1.1.0 preview 2](https://github.com/ResearchForumOnline/Quantumfied/releases/tag/v1.1.0-preview.2) runs offline in a browser with WebAssembly. Open `Quantumfied.html`, then **V14 weights → ZChip Mind** to inspect packed bytes.
- The [AgentZERO 1.2.0 source verifier](https://github.com/ResearchForumOnline/AgentZERO/tree/006a55d3b0d395700e04cf00da6d87f70209023e) checks an OpenZero download folder offline. It can flag missing ZMath or Voice files before installation.

### Research and examples

**What changed in the large model?** [SpectraMind-Q ZChip Fit 3](https://talktoai.org/research/spectramind-q-zchip-fit-3/) includes a free paper, a comparison of two scoring methods and a new test pair. Tuning attention added ten correct answers on 200 reused prompts. The simulated circuit scales added no further gain.

[Try a free ZMath example](https://talktoai.org/knowledge/#sample) · [Train a small language model on a CPU with the US$1 2027 Collection](https://talktoai.org/knowledge/)

## Before updating

- Check the app version and device type. Microsoft Store, Google Play and direct GitHub downloads can update on different schedules.
- Keep a copy of important files. Follow the setup notes for your current edition and compare downloaded files with the published checksums.
- Read [the first-run guide](https://talktoai.org/first-run/#reuse) before downloading a second copy of the 30.13 GB Fit 3 model.

## Earlier work and references

- [July 2026 updates](CHANGELOG.md#2026-07-09) cover CallChat, website assistants, deployment and other projects. Dated prices and links describe those earlier releases.
- [Public links](docs/public-links.md) list current project pages, research and documentation.
- [System notes](systems/) and [public agent routing](docs/public-agent-routing.md) explain earlier changes by project.
- [Release checklist](docs/release-checklist.md) and [publication boundaries](SECURITY-BOUNDARY.md) cover contributions to this repository.

## Public Release Boundary

This repository does not include API keys, OAuth secrets, SSH keys, cookies, passwords, database credentials, server logs, private deployment paths, Matrix signing keys, private ZMath / Shield implementation code, customer data, payment data, raw DNA data, or protected research internals.

Public documents describe behaviour, user benefits, safe architecture boundaries, and where to learn more.
