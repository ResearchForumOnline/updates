# TalkToAi release history

Find out what changed, which download applies to your device and how to try a feature. The [changelog](CHANGELOG.md) keeps the newest entries first. Each app publishes its own downloads.

[First local chat](https://talktoai.org/first-run/) · [Project hub](https://github.com/ResearchForumOnline/ZEROtalktoai) · [Downloads](https://talktoai.org/downloads/) · [Support](https://talktoai.org/support/)

## December 2026

| Release | What to try |
| --- | --- |
| [TalkToAi Code 9.9.2](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/tag/v9.9.2) | Ask “Who are you?” followed by “What LLM are you?” for two different answers. Choose **Code language → ZMath Code (.zm)** for a task. Try **Draw yourself offline**, interrupt a spoken reply or use the [practice slate](https://talktoai.org/talktoai-code/practice/) with PC Pilot. |
| [Agent Zero for Android 1.9](https://github.com/ResearchForumOnline/talktoai-code-android/releases/tag/v1.9-android) | Ask for a short answer or a deliberate repetition. Local replies can condense accidental loops while preserving code and requested repeats. |
| [ZERO ONE Desktop 8.7.0](https://github.com/ResearchForumOnline/ZERO-ONE-Desktop/releases/tag/v8.7.0) | Open **OpenZero → Inspect a V14 word**. Edit the two input values and weights to see the products and the total. |
| [ZERO ONE Mobile 0.6.0](https://github.com/ResearchForumOnline/ZERO-ONE-Mobile/releases/tag/v0.6.0) | Use **Tools** to see how the same bits map to different signed values. Try the [web app](https://talktoai.org/ZeroOne/app/) before installing. |
| [ZChip Auto 0.3.2](https://github.com/ResearchForumOnline/ZChip/releases/tag/v0.3.2) | Run the built-in guide without a separate model download. It uses less temporary memory when loading weights. |
| [OpenZero 7.5.0](https://github.com/ResearchForumOnline/OpenZero/releases/tag/v7.5.0) | Fit 3 measures the prompt against your server’s available space and reserves room to reply. [Check the node offline](systems/openzero.md). |
| [ZMath Code 0.1.11](https://github.com/ResearchForumOnline/ZMath-Code/releases/tag/v0.1.11) | Write a function once in ZMath and generate a Python, JavaScript or Kotlin module with `emit-host`. |
| [FrontDeskAgent 0.3.0](https://github.com/ResearchForumOnline/FrontDeskAgent/releases/tag/v0.3.0) | Search business notes by distinct words. Try “parking?” and compare “car” with “card”. [See integration notes](systems/frontdeskagent.md). |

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
