# FrontDeskAgent Updates

FrontDeskAgent is the self-hosted AI receptionist and customer-response project.

## 0.3.0 · 28 December 2026

[FrontDeskAgent 0.3.0](https://github.com/ResearchForumOnline/FrontDeskAgent/releases/tag/v0.3.0) ranks the latest 200 local notes and returns up to five results. Distinct matching words count first, then the title, tags and recency. Add tags for synonyms or spelling variants. The ranker recognises “parking?” as “parking” without matching “car” inside “card”.

Try a test note about parking and a second note about card payments. Check each query before relying on the results. See the [OpenZero node update](openzero.md) for the local prompt budget.

## 0.2.0 · 28 December 2026

[FrontDeskAgent](https://github.com/ResearchForumOnline/FrontDeskAgent) can follow the model selected in [OpenZero 7.4](openzero.md) or keep an explicitly chosen model. When a current node lists its models, FrontDeskAgent checks availability before sending a conversation. Older chat-only connections can report readiness as unknown.

If OpenZero answers, the receptionist can return that answer without waiting for unused fallback services. The [setup guide](https://github.com/ResearchForumOnline/FrontDeskAgent/blob/main/docs/OPENZERO_INTEGRATION.md#using-openzero-74) explains how to test a handoff with sample data.

## Public Features

- Website receptionist demo.
- Self-hosted deployment direction.
- OpenZero CPU-first AI lane.
- Optional hosted API fallback where needed.
- Voice assistant direction.
- Business-friendly scripts, FAQs, and setup docs.

## Earlier work

- Improved the public receptionist demo so it can call the OpenZero-backed model route.
- Reduced the old repeated-answer fallback behaviour.
- Added better demo wording for visitor questions.
- Kept abuse controls in place without publishing exact private thresholds.
- Updated GitHub documentation around the live demo and self-hosted use.

## Public Boundary

Public FrontDeskAgent docs should explain what businesses can install and test. They should not include private endpoints, keys, internal paid-service secrets, customer data, or protected operational logs.
