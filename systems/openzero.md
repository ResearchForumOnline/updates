# OpenZero Updates

OpenZero runs models on a Linux node you control. It can serve a local chat panel and connected apps through an OpenAI-compatible API.

## 7.5.0 · 28 December 2026

[OpenZero 7.5.0](https://github.com/ResearchForumOnline/OpenZero/releases/tag/v7.5.0) uses a bundled ZMath module to budget room for a reply. It uses the prompt count from your local Fit 3 server and respects a smaller server slot. If the conversation no longer fits, the node asks you to shorten it and keeps the conversation history intact.

From the node directory, run `python3 fit3_server.py --check-v14`. This verifies 1,024 signed input and weight pairs and a two-term score of −23 without downloading a model. [Read the Fit 3 setup guide](https://github.com/ResearchForumOnline/OpenZero/blob/v7.5.0/openzero/docs/FIT3.md).

## 7.4.0 · 28 December 2026

[Release files](https://github.com/ResearchForumOnline/OpenZero/releases/tag/v7.4.0) · [Install or upgrade](https://github.com/ResearchForumOnline/OpenZero/blob/v7.4.0/openzero/docs/INSTALL.md) · [Fit 3 server guide](https://github.com/ResearchForumOnline/OpenZero/blob/v7.4.0/openzero/docs/FIT3.md)

| Starting point | What happens |
| --- | --- |
| Fresh standard install | The installer prepares Ollama and tries Ministral. Use `--skip-model` to set up the software without downloading a model. |
| Fresh install with `--large` | Supply a separate 30.13 GB Fit 3 GGUF and start a local llama.cpp server. The installer skips Ollama and leaves the model download to you. |
| Existing node | Back up your configuration before updating. Your selected model stays in place. Check the Fit 3 server before choosing to switch. |

In the node directory, run `python3 fit3_server.py --status`. A ready server reports `spectramind-q` without receiving a prompt. Keep its port private. Restart the server after a reboot.

The watchdog leaves Ollama alone while Fit 3 is selected. Runtime repair needs explicit permission to download fallback Ollama models. A missing server leaves the saved selection intact.

[FrontDeskAgent](frontdeskagent.md) can use the node. For desktop chat without a server, follow the [first-run guide](https://talktoai.org/first-run/).

## Public Role

- Runs local model workflows where possible.
- Provides OpenAI-compatible API-style routes for connected products.
- Supports website agents, Matrix bots, research workflows, and self-hosted deployments.
- Works as the preferred local brain for CallChat, FrontDeskAgent, and ZeroThink integrations.

## Earlier work

- Added a smaller public model lane for fast website answers.
- Kept a deeper model lane for heavier reasoning.
- Tested multiple model sizes for CPU practicality.
- Added queueing/concurrency protection around public model access.
- Improved documentation around the bridge between OpenZero, ZeroThink, CallChat, and FrontDeskAgent.
- Kept private runtime settings, endpoints, keys, and protected internals out of public docs.

## Public Messaging

OpenZero should be described as practical local AI infrastructure: a self-hosted node that can serve useful models, agents, voice tools, and product integrations without forcing every feature through a paid external provider.
