# TalkToAi release history

Find out what changed, which download applies to your device and how to try a feature. The [changelog](CHANGELOG.md) keeps the newest entries first. Each app publishes its own downloads.

[First local chat](https://talktoai.org/first-run/) · [Project hub](https://github.com/ResearchForumOnline/ZEROtalktoai) · [Downloads](https://talktoai.org/downloads/) · [Support](https://talktoai.org/support/)

## December 2026

### Updated on 29 December

| Release | What to try |
| --- | --- |
| [TalkToAi Code 9.9.10](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/tag/v9.9.10) | In **Call tools**, choose **Warm up model and voice before calling**. For a call with the microphone off, choose **Type and listen**. |
| [ZMath Code 0.1.16](https://github.com/ResearchForumOnline/ZMath-Code/releases/tag/v0.1.16) | Run `zmath new racer MyFlight` and `zmath native-game MyFlight --check`. Try the native 3D game on Windows or export a replay frame. |
| [ZChip Auto 0.3.7](https://github.com/ResearchForumOnline/ZChip/releases/tag/v0.3.7) | On Windows x64, right-click the tray icon and choose **Create verified ZIPs**. Drop up to eight files and press **Create ZIPs**. Each original gets a separate archive. |
| [OpenZero 7.6.1](https://github.com/ResearchForumOnline/OpenZero/releases/tag/v7.6.1) | In the node folder run `python fit3_server.py --plan --cpu`. See how many CPUs are available and how many workers the model would use, without loading it. |

### Also available

| Release | What to try |
| --- | --- |
| [Agent Zero for Android 1.11](https://github.com/ResearchForumOnline/talktoai-code-android/releases/tag/v1.11-android) | Open **Models** for a memory hint before loading a larger model. The full APK includes the offline starter. The small APK downloads it on request. |
| [ZERO ONE Desktop 8.9.0](https://github.com/ResearchForumOnline/ZERO-ONE-Desktop/releases/tag/v8.9.0) | Use the lightweight Gemma4 E2B model or point the app at your existing SpectraMind Q ZChip Fit 3 file. The app checks available resources before generation. |
| [ZERO ONE Mobile 0.8.0](https://github.com/ResearchForumOnline/ZERO-ONE-Mobile/releases/tag/v0.8.0) | Press **Back** on Android or **Escape** on a keyboard to close one layer. The app checks whether your note has finished saving before you leave. |
| [FrontDeskAgent 0.4.0](https://github.com/ResearchForumOnline/FrontDeskAgent/releases/tag/v0.4.0) | Try a fictional customer enquiry. Automatic routing checks eligible engines in order. You can also select one engine explicitly. |
| [Quantumfied 1.1.0 preview 3](https://github.com/ResearchForumOnline/Quantumfied/releases/tag/v1.1.0-preview.3) | Open `Quantumfied.html` offline in a browser with WebAssembly. Change the event count and watch the phase arrow move. The simulator runs on your CPU. |

### Check an OpenZero download

The [AgentZERO 1.3.0 source verifier](https://github.com/ResearchForumOnline/AgentZERO/tree/7724d1f098415733d4e2e36e8f7d059da6d891ff) checks the installer, archive and checksums without running the installer. Save the files from one release together. Run `python verify_openzero.py DOWNLOAD_FOLDER --min-version 7.6.1` from the verifier folder, replacing `DOWNLOAD_FOLDER` with the path to those files.

### Research and examples

**When do more workers help?** Read the [ZChip adaptive worker study](https://github.com/ResearchForumOnline/research/tree/main/papers/zchip-adaptive-workers-1.0). Try the scheduling examples offline with `zmath new schedule Lab` and `zmath run Lab/team.zm`. A result of `1` means the example passed its checks on sample data. To see worker changes on your PC, create a ZIP with ZChip Auto.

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
