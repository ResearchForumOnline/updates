# Changelog

Newest public-safe updates are listed first.

## 2026-12-29

### ZIPs that adapt to your workload

[ZChip Auto 0.3.7](https://github.com/ResearchForumOnline/ZChip/releases/tag/v0.3.7) adds **Create verified ZIPs** to the Windows x64 tray. Choose one to eight local files. ZChip reads back each archive and checks its contents and CRC before saving it beside the original. If a later file fails, earlier verified ZIPs stay in place.

Automatic mode usually uses two or four software workers. Small jobs can use one. On a long job with enough capacity, ZChip can compare four, six and four workers. It keeps six only if throughput beats both four-worker runs and the CPU cost and delay checks pass. The limit applies to this compression job. Read the [adaptive worker study](https://github.com/ResearchForumOnline/research/tree/main/papers/zchip-adaptive-workers-1.0) for the experiments and limitations.

### Voice startup and screenshot checks

[TalkToAi Code 9.9.10](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/tag/v9.9.10) can prepare parts of the local Kokoro voice in parallel on multicore computers. In AI Person or Agent Zero, open **Call tools** to warm up the model and voice before calling. The wait still depends on the selected model and current load.

- PC Pilot counts the time spent capturing and saving a screenshot toward its 30-second click limit. Moving the target window or stopping the action during the final check invalidates the screenshot.
- Type `/zchip auto` by itself in Chat to see the number of logical processors and a local guide to ZIP workers. The command leaves files and settings alone. Use the separate ZChip Auto app to create archives.

### A native game with editable ZMath code

[ZMath Code 0.1.16](https://github.com/ResearchForumOnline/ZMath-Code/releases/tag/v0.1.16) includes Aster Run, a hover race through crystal islands. Start with a fresh folder. The first two commands need only ZMath. Building the game also requires a trusted local C17 compiler such as Zig.

```powershell
zmath new racer MyFlight
zmath native-game MyFlight --check
zmath native-game MyFlight -o Aster.exe
.\Aster.exe --glow
```

On Windows, press **Space** to start and **Tab** to switch between perspective and overhead views. Collect mint diamonds and avoid red barriers. The project README covers replay checks and frame export on Windows, Linux and macOS. The separate `zmath new schedule Lab` example lets you explore V14 worker decisions on sample data.

### Calls and computer use

[TalkToAi Code 9.9.9](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/tag/v9.9.9) can remove an introduction repeated at the end of a new answer in AI Person and Agent Zero calls. It preserves requested repetitions and quotes. A call can prepare an opening while the model finishes, then discard pending audio if interrupted. Startup time still depends on the model, voice and system load.

- ZMath Code mixes audio channels, resamples recordings and checks for quiet input before local transcription. The source kit includes the WAV header needed to build the same native routine. A portable implementation remains available.
- Desktop controls check for cancellation and time limits during window inspection, scrolling and waits. A late result is discarded. Try a harmless task on the [practice slate](https://talktoai.org/talktoai-code/practice/).

### A game and a 3D design from the command line

[ZMath Code 0.1.15](https://github.com/ResearchForumOnline/ZMath-Code/releases/tag/v0.1.15) includes Orbit Spritz, the Quarta vase designer and a camera and collision example called Crossing. With `zmath` on your command path, start a game in a fresh folder.

```text
zmath new game MyRun
zmath play MyRun
```

Press **Space** to start. In `orbit.zm`, change `let speed = 8 + next // 6` to `let speed = 8 + next // 4`. Save and reload to make later gates arrive faster. Stop the preview with **Ctrl+C** and run `zmath bundle MyRun -o Orbit.html` to make a self-contained page. Only preview projects you trust.

For a design, run `zmath new design MyVase` followed by `zmath play MyVase`. Choose **Export model** to save an STL or OBJ in millimetres. Check the scale and wall thickness in your slicer before printing. These examples use ZMath for rules and geometry, with browser drawing and input. Native projects can read tightly packed V14 words through the read-only `v14le` binding.

### Local model checks and worker limits

- [ZChip Auto 0.3.6](https://github.com/ResearchForumOnline/ZChip/releases/tag/v0.3.6) can pause a large automatic model check on Windows when you start working or CPU load rises. Pausing can extend the check. **Ask ZChip Mind → Exact counts** shows ten monitor readings. Repeated scans count again. The separate two-prompt CPU example in the source is an experiment for developers.
- [OpenZero 7.6.1](https://github.com/ResearchForumOnline/OpenZero/releases/tag/v7.6.1) uses the smallest available positive CPU count reported by the machine, process and affinity checks for local worker planning. A process restricted to two CPUs now plans two workers even if you request eight. Compare `python fit3_server.py --plan --cpu` with `python fit3_server.py --plan --cpu --threads 1` in the node folder. Both commands leave settings and model files untouched.

## 2026-12-28

### Mobile, desktop and local services

- [Agent Zero for Android 1.11](https://github.com/ResearchForumOnline/talktoai-code-android/releases/tag/v1.11-android) keeps recent exchanges together in long local chats. The Models screen warns if a larger model may exceed available memory. Play installations and direct APKs update separately.
- [ZERO ONE Desktop 8.9.0](https://github.com/ResearchForumOnline/ZERO-ONE-Desktop/releases/tag/v8.9.0) checks the model’s memory needs and reply budget, then sends the same messages it checked even if you edit the conversation during loading. A retry protects a partial download when the server returns the full file.
- [ZERO ONE Mobile 0.8.0](https://github.com/ResearchForumOnline/ZERO-ONE-Mobile/releases/tag/v0.8.0) gives you a chance to retry or copy a note after a failed save. Repeated taps on **Check services** share a single reachability check.
- [FrontDeskAgent 0.4.0](https://github.com/ResearchForumOnline/FrontDeskAgent/releases/tag/v0.4.0) selects complete business notes within a 6,000-character limit. Long spoken replies stop at a boundary within 5,000 characters and report the cut.
- [Quantumfied 1.1.0 preview 3](https://github.com/ResearchForumOnline/Quantumfied/releases/tag/v1.1.0-preview.3) uses ZMath Code to calculate the 72 positions on its phase dial. Editing a setting clears old results. The offline simulator checks sample totals and V14 words before export.
- The [AgentZERO 1.3.0 verifier](https://github.com/ResearchForumOnline/AgentZERO/tree/7724d1f098415733d4e2e36e8f7d059da6d891ff) checks archive entry counts and expanded sizes before reading file contents. It also checks the OpenZero release version and required files.

### Shorter introductions and more reliable controls

- [TalkToAi Code 9.9.3](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/tag/v9.9.3) checks for repeated introductions and closing offers before speaking. **Replay** follows the spoken answer, leaving command examples on screen. On Windows, you can end a call while generated WAV speech is playing and start another without waiting for the old audio buffer. System voices manage their own playback.
- PC Pilot checks a field again after typing and reads a checkbox before changing it. A clock ticking on the page is no reason to repeat a click. Try the [practice slate](https://talktoai.org/talktoai-code/practice/).
- [Agent Zero for Android 1.10](https://github.com/ResearchForumOnline/talktoai-code-android/releases/tag/v1.10-android) catches four matching short greetings at the start of a local reply. The check skips cloud replies, code examples and deliberate repeats. The direct edition compares version numbers with ZMath so it can recognize 1.10 as newer than 1.9. Google Play installations update through Play.

### Search and signed values

- [ZERO ONE Desktop 8.8.0](https://github.com/ResearchForumOnline/ZERO-ONE-Desktop/releases/tag/v8.8.0) finds commands even when the words are out of order. [ZERO ONE Mobile 0.7.0](https://github.com/ResearchForumOnline/ZERO-ONE-Mobile/releases/tag/v0.7.0) searches apps and help by multiple keywords offline.
- In either V14 inspector, expand **Compare signed weights** and choose **Try cancellation**. Two different pairs of products add up to zero. Change **Input 1** to **2** to see the totals diverge. The inspector also remembers the original payload and highlights changes when you flip more than two bits.
- [Quantumfied 1.1.0 preview 2](https://github.com/ResearchForumOnline/Quantumfied/releases/tag/v1.1.0-preview.2) adds a packed bytes view for **ZChip Mind**. The offline lab checks the row length, padding and V14 words before calculating with up to 16 signed inputs.

### Local projects and services

- [ZMath Code 0.1.12](https://github.com/ResearchForumOnline/ZMath-Code/releases/tag/v0.1.12) adds Go to `emit-host`. Python, JavaScript, Kotlin and Go can use read-only vectors with `dot` and `zdot`. In TalkToAi Code, choose **More → New ZMath Code task** to use the bundled compiler.
- [ZChip Auto 0.3.3](https://github.com/ResearchForumOnline/ZChip/releases/tag/v0.3.3) waits for two CPU readings at or below 70% after a busy reading. A missing reading keeps checks paused. Windows also checks the age of saved results, file sizes and recovery records before reuse.
- [OpenZero 7.5.1](https://github.com/ResearchForumOnline/OpenZero/releases/tag/v7.5.1) preserves instructions and the newest local Ollama request, removes whole older exchanges when needed and includes uploaded text once. The download again includes the Voice skill.
- The [AgentZERO 1.2.0 source verifier](https://github.com/ResearchForumOnline/AgentZERO/tree/006a55d3b0d395700e04cf00da6d87f70209023e) checks packaged ZMath and Voice files against the OpenZero release version. Run `python verify_openzero.py DOWNLOAD_FOLDER --min-version 7.5.1` with the folder containing the installer, runtime ZIP and both checksums.
- [FrontDeskAgent 0.3.1](https://github.com/ResearchForumOnline/FrontDeskAgent/releases/tag/v0.3.1) checks for accidental repeats of one to three sentences within a reply. The check runs locally and preserves different numbers, quoted text and requests to repeat a message.

### Three questions for Agent Zero

[TalkToAi Code 9.9.2](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/tag/v9.9.2) separates the assistant’s introduction, the selected language model and the tools available in chat. In AI Person, try “Tell me about yourself and what you can do.” Both characters can answer this short follow-up locally. Either character can still repeat an idea in a longer conversation.

### ZMath Code across desktop, mobile and local services

- [ZMath Code 0.1.11](https://github.com/ResearchForumOnline/ZMath-Code/releases/tag/v0.1.11) generates modules for Python, JavaScript and Kotlin. A packaged app can run those functions locally without starting another compiler. The native interface, browser and mobile layers keep their existing frameworks.
- [TalkToAi Code 9.9.1](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/tag/v9.9.1) adds a per-task ZMath option and a local compiler. In Act mode, create a .zm project. Open **Check or run .zm**, choose **score** and enter `[3, 2], [1465, 12382]`. The expected result is −23. [See setup and downloads](https://talktoai.org/talktoai-code/#api-update).
- In AI Person, choose **Type and listen** to keep the microphone off. The playback clock now controls the timing of gaze, gestures and sleeves. The app checks outgoing speech for loops and can clarify uncertain words. **Interrupt** stops a reply. Recognition and model answers can still be wrong.
- Ask **Draw yourself offline** for a locally rendered portrait. For an editable scene, use Act mode and ask for a Blender design. PC Pilot rechecks changed controls and stops after an uncertain result.
- [Agent Zero for Android 1.9](https://github.com/ResearchForumOnline/talktoai-code-android/releases/tag/v1.9-android) checks repeated passages in local replies. Code and explicit requests for repetition stay intact. [Choose an APK](https://android.talktoai.org/) or [install from Google Play](https://play.google.com/store/apps/details?id=com.aistudio.talktoai.rfzqxk).
- [ZERO ONE Desktop 8.7.0](https://github.com/ResearchForumOnline/ZERO-ONE-Desktop/releases/tag/v8.7.0) and [ZERO ONE Mobile 0.6.0](https://github.com/ResearchForumOnline/ZERO-ONE-Mobile/releases/tag/v0.6.0) add an interactive signed dot product. The V14 inspector explains why ZChip offset 16 and ZMath two’s complement can read a word differently.
- [ZChip Auto 0.3.2](https://github.com/ResearchForumOnline/ZChip/releases/tag/v0.3.2) reduces temporary allocation for the local guide. Its decoder resumes normal decoding after a recoverable group and still stops at an unrecoverable word.
- [OpenZero 7.5.0](https://github.com/ResearchForumOnline/OpenZero/releases/tag/v7.5.0) checks a Fit 3 prompt against the configured server slot before generation. [FrontDeskAgent 0.3.0](https://github.com/ResearchForumOnline/FrontDeskAgent/releases/tag/v0.3.0) ranks local notes by distinct matching words.

### Research, comparison and practice

- The free [SpectraMind-Q ZChip Fit 3](https://talktoai.org/research/spectramind-q-zchip-fit-3/) page links the [paper DOI](https://doi.org/10.5281/zenodo.25676708), model files, citations and a test pair. Compare equivalent answers and exact text before deciding which score fits your use case.
- The [2027 Collection](https://talktoai.org/knowledge/) is a separate one-time US$1 download. It contains a CPU fine-tuning tutorial, six training runs, five studies and four offline labs. [Try an example for free](https://talktoai.org/knowledge/#sample).

### Earlier releases on the same date

### Desktop chat, calls and computer use

- [TalkToAi Code 9.8.0](https://github.com/ResearchForumOnline/TalkToAi-Code/releases/tag/v9.8.0) shows progress while ComfyUI starts. Use **Models → Media → Test local engine** to check the selected workflow without submitting an image.
- AI Person can play a typed question’s answer with the microphone off. It can retry a repeated reply and stop old speech when a call ends or the speaker changes.
- On Windows, PC Pilot requires a fresh preview for a point click and limits desktop input to one action per model turn. It reports when the result is uncertain. Try the [film slate](https://talktoai.org/talktoai-code/practice/) and compare the reported reel ID with the one on screen.
- [Agent Zero 1.8 for Android](https://github.com/ResearchForumOnline/talktoai-code-android/releases/tag/v1.8-android) waits when local replies arrive faster than the screen can display them. It can condense repeated passages and shows a notice when it does so. This change applies to local replies.

### Using one Fit 3 download

- [ZERO ONE Desktop 8.6.0](https://github.com/ResearchForumOnline/ZERO-ONE-Desktop/releases/tag/v8.6.0) verifies an existing Fit 3 GGUF before starting the CPU engine. Select the file again next session. This option needs at least 16 GB of RAM, with 32 GB or more recommended.
- [OpenZero 7.4.0](https://github.com/ResearchForumOnline/OpenZero/releases/tag/v7.4.0) supports a separate local llama.cpp server. New Linux nodes can select Fit 3 with `--large` and supply the file separately. Standard installs keep Ministral. Updates preserve the selected model. See [setup and migration](systems/openzero.md).
- [FrontDeskAgent 0.2.0](https://github.com/ResearchForumOnline/FrontDeskAgent/blob/main/CHANGELOG.md) checks a current OpenZero node for the selected model before sending a conversation. [Read the integration changes](systems/frontdeskagent.md).
- [ZChip Auto 0.3.1](https://github.com/ResearchForumOnline/ZChip/releases/tag/v0.3.1) can inspect a portable TalkToAi Code profile on Windows. The `talk-models` command compares byte counts. **Model recovery → Check models** requests a full check. Keep a separate backup.

### Signed V14 examples

- [ZERO ONE Mobile 0.5.1](https://github.com/ResearchForumOnline/ZERO-ONE-Mobile/releases/tag/v0.5.1) and Desktop 8.6.0 include offline word inspectors. Mobile also confirms note saves and keeps unsaved text visible if a save fails.
- [ZMath Code 0.1.9](https://github.com/ResearchForumOnline/ZMath-Code/releases/tag/v0.1.9) adds signed V14 diagnostics. Try `zmath v14 inspect 3629` or type `/v14 inspect 3629` in TalkToAi Code. The word means **0** under ZMath and **−16** under ZChip. The reading depends on the signed convention.

### Guides and research

The [first-run guide](https://talktoai.org/first-run/) explains small and large model choices. Its browser check compares the file name and size locally. Let the app verify the contents. The [Fit 3 study](https://talktoai.org/fit-3/#study) and [public research library](https://talktoai.org/research/) are free to read. The separate [Research Archive, Volume 01](https://talktoai.org/knowledge/) offers four working papers with code and test data for US$1. [Read a free example](https://talktoai.org/knowledge/#sample).

## 2026-07-21

### Storage and recovery review

The [Zmail review](systems/zmail.md) covered storage growth, incremental backups and disaster recovery for Zmail and ZeroThink. The review made no change to user quotas or guaranteed recovery times.

## 2026-07-18

### ZeroThink navigation

The [ZeroThink landing page](systems/zerothink.md#july-2026-navigation) grouped tools by task and separated public tools from workspaces that require sign-in.

## 2026-07-09

### CallChat Q Call Sales and GitHub Boundary

- Published the CallChat public GitHub update for Q Call secure-comms licensing.
- Added public-safe Q Call buyer guidance, sales flow, pricing copy, and AI-agent sales-nurture behaviour.
- Documented the live offer as USD $55/month or USD $550/year for unlimited users on one approved public server IP.
- Added a public website license-page template and live buy/capture links to https://callchat.org/license/.
- Kept private Shield/ZMath implementation, entitlement logic, payment secrets, customer lead data, production credentials, and server internals outside public GitHub.
- Rechecked the live CallChat home, pricing, and license pages after deployment.

## 2026-07-08

### Public Agent Reliability

- Added a visitor-safe timeout path so public website agents return useful answers quickly even when a local CPU model is busy.
- Tightened product-quality guards for TalkToAI, CallChat, and FrontDeskAgent public agents so weak, repeated, or off-brand model replies fall back to stronger product guidance.
- Improved TalkToAI ecosystem answers for build questions, OpenZero, ZeroThink, CallChat, FrontDeskAgent, FreeWebPanel, ZSEC, docs, and research routes.
- Improved CallChat answers around Element setup, Shield/ZMath protected files, normal Matrix chat staying free, and the difference between the hosted service and paid self-hosted Shield licensing.
- Retested public agent routes through the approved website endpoint after deployment.
- Kept private bridge internals, server addresses, keys, credentials, protected ZMath/Shield implementation, and sensitive deployment details out of public documentation.

## 2026-07-07

### Public AI Agents

- Reworked the website agent path so the public widgets call an OpenZero-backed bridge before falling back to canned product guidance.
- Added a fast CPU-friendly public model lane for normal website questions.
- Kept a deeper OpenZero model lane available for heavier reasoning and Matrix-side assistant work.
- Added queueing around the upstream model path so simultaneous site visitors do not overload the CPU host.
- Retained deterministic fallback answers only for outages, timeouts, or empty model replies.
- Added public-agent fact guards and an instant curated answer lane for common site questions, reducing repeat/static behaviour and avoiding product-drift claims.
- Expanded public voice work through local Voicebox-style audio generation and browser speech where available.
- Removed public wording that exposed exact daily usage limits on pages.

### CallChat

- Improved the CallChat public website, downloads page, Shield page, pricing language, admin visibility, and Matrix/Element guidance.
- Added public-facing CallChat docs for Element setup, live web client usage, Zero Bot, Q-Calls, Shield/ZMath, and self-hosting.
- Clarified that standard Matrix-compatible secure chat on CallChat stays free.
- Clarified that ZMath / CallChat Shield is optional premium licensing for self-hosted servers, with CallChat's own public service acting as the showcase lane.
- Added public GitHub direction for a CallChat repo that can install or guide Synapse, Element, OpenZero integration, and website widget options while excluding private Shield implementation.
- Added a stronger CallChat open graph/share image and video content updates.

### TalkToAI

- Improved the TalkToAI public agent so it can answer ecosystem questions through the model-backed bridge instead of repeating one static introduction.
- Updated public site wording to remove internal-sounding copy and keep the visitor as the audience.
- Removed unwanted footer references from the public site where requested.
- Kept the main TalkToAI route focused on ecosystem discovery, docs, projects, AI guides, and research pathways.

### FrontDeskAgent

- Updated the live receptionist demo path so it can answer business visitor questions through the OpenZero-backed lane.
- Added public docs describing self-hosted receptionist deployment, website widget direction, and OpenZero CPU-first operation.
- Kept FrontDeskAgent GitHub public-safe by excluding private credentials, paid service internals, and protected model routing details.

### ZeroThink

- Hardened the Research Paper Creator flow for literature expansion, survey drafts, claim/evidence graph planning, provenance notes, and export reliability.
- Scoped the provenance-aware survey expansion workflow to the research and paper-creator lanes rather than the main general ZeroThink route.
- Documented the workflow where public papers/articles feed AI extraction, claim/evidence graphs, classical baselines, optional quantum or simulator candidate methods, comparisons, and auditable reports.
- Continued protecting private prompts, private keys, and non-public research internals.

### OpenZero

- Tested lighter public-serving models for speed and kept the faster public route separate from deeper OpenZero reasoning.
- Documented the bridge role more clearly: OpenZero can serve local CPU models, website agents, Matrix bots, and other TalkToAI products without needing paid hosted voice or LLM services for every interaction.
- Kept sensitive runtime details, private routes, and operator credentials out of public GitHub updates.

### QuantumEncryption1

- Added or improved the quantum-ready evidence and provenance workflow route.
- Added paper-creator and evidence workflow links so students and researchers can see how claim/evidence graph expansion fits the research lane.
- Improved the QE1 agent path so normal questions use a local model route before safe fallback.
- Fixed UI issues in the header and public page layout.
- Kept public wording cautious: research-ready, provenance-aware, and security-aware without unsupported approval claims.

### FreeWebPanel

- Continued UI, speed, product clarity, Softaculous compatibility direction, admin/end-user usability, and monetisation path work.
- Clarified that site-owner licensing payments are separate from hosting customers' own payment configurations.
- Kept FreeWebPanel public material focused on install, hosting operations, security, docs, and customer onboarding.

### ZSEC

- Repaired and expanded public GitHub presentation.
- Improved public page styling and documentation around security-only Linux update automation.
- Kept language focused on read-only advisory data, update discipline, and server-hardening workflows.

### GitHub Public Boundary

- Created this updates repository as a public, non-sensitive change ledger.
- Excluded private implementation details, credentials, logs, exact private deployment paths, payment data, private research files, and protected ZMath / Shield internals.
- Avoided unrelated private projects.

## 2026-07-06

- Expanded CallChat with Matrix/Element-compatible planning, Synapse template docs, Android app planning, Shield threat-model docs, AI bot planning, user manuals, downloadable guides, and public site pages.
- Improved site agents and voice experiments across CallChat, TalkToAI, and FrontDeskAgent.
- Added CallChat GitHub planning for a public self-host route while keeping proprietary encryption source private.

## 2026-07-04

- Expanded OpenZero public GitHub front page so users can see more of the local AI node capability surface.
- Added OpenZero update notes, CPU runtime docs, bridge docs, Voicebox direction, and model guidance.
- Updated TalkToAI Docs with updates pages, manual links, PDF guides, cleaner navigation, and product pages.
- Rebuilt ZeroThink, OpenZero, and FreeWebPanel manuals.
- Removed public-facing crypto-style distractions from OpenZero presentation while preserving internal compatibility where needed.

## 2026-07-03

- Improved ZSEC page design and GitHub content.
- Continued UI and speed work across TalkToAI, docs, FreeWebPanel, and related public pages.
- Restored and expanded ZeroThink FAQ coverage from older backup material where safe.
- Improved ZeroThink reasoning, model, and provider key documentation.

## 2026-07-02

- Rebuilt docs.talktoai.org as a large documentation hub with product pages, manuals, videos, FAQ, business pages, service pages, contact, and TalkToAI Quiz.
- Added book-style online readers and PDFs for key products.
- Improved clean URL handling, navigation, SEO structure, and public documentation layout.

## Earlier 2026

- TalkToAI, ZeroThink, OpenZero, ZMath, DNA Lab, ZSEC, FreeWebPanel, QuantumEncryption1, courses, docs, and satellite sites were shaped into a connected public ecosystem.
