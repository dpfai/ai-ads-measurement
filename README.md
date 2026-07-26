# AI Ads Measurement

An evidence-based framework for measuring advertising in conversational AI, AI-powered search, and agentic commerce.

AI advertising creates a measurement problem that conventional click attribution cannot solve on its own. Ads may influence a user without generating a click, paid placements and organic AI recommendations may affect demand simultaneously, and some platforms do not expose AI-specific placement reporting at all.

This project studies how to measure those effects with first-party data, incrementality experiments, and experiment-calibrated marketing mix modeling.

## Key Findings

- **ChatGPT Ads** now supports self-serve campaign management, CPM and CPC buying, Pixel measurement, a Conversions API, and supported U.S. state, city, DMA, and ZIP campaign targeting. This makes a ChatGPT-only geo test possible in principle; advertisers still receive aggregate performance reporting, not users' private conversations.
- **Google AI Overviews** can contain ads from existing Search, Shopping, and Performance Max campaigns, but Google does not currently provide AI Overview-specific segmented reporting.
- **Amazon Sponsored Prompts** offers the most complete closed-loop reporting of the major AI-native ad formats, including prompt-level impressions, clicks, spend, sales, ACOS, ROAS, and seven-day orders.
- **Perplexity** ended its advertising experiment in 2026 and is currently more relevant as an earned-visibility and referral source than as a scalable paid channel.
- Platform-reported ROAS describes attributed outcomes. It does not establish how many of those outcomes were caused by advertising.

## Measurement Framework

```text
Ad delivery
    ↓
Engagement and first-party events
    ↓
Attributed conversions and customer value
    ↓
Incrementality experiments
    ↓
Experiment-calibrated MMM and budget decisions
```

The project separates three signals that are often incorrectly combined:

1. **Paid AI delivery** — ads served in an AI experience.
2. **Earned AI visibility** — brands cited or recommended in organic AI answers.
3. **AI referral traffic** — visits arriving from AI platforms, whether paid or organic.

## Research

| Document | Purpose |
|---|---|
| [Decision-Oriented Product Brief](./research/Decision_Oriented_Product_Brief.md) | Customer problems, platform data, competitors, product options, MVP decision, and implementation specification |
| [Industry Landscape and Research](./research/AI_Ads_Measurement_Deep_Research_2026-07.md) | Platform progress, current measurement capabilities, evidence, and product opportunities |
| [Measurement Methods](./research/Measurement_Methods.md) | Attribution, incrementality, MMM, proxy metrics, and method selection |
| [Data Architecture](./research/Data_Architecture.md) | Event model, data-quality controls, reconciliation, and privacy principles |
| [Experiment Playbook](./research/Experiment_Playbook.md) | User holdouts, geo experiments, switchbacks, power analysis, and reporting |
| [Product Roadmap](./research/Product_Roadmap.md) | A practical 90-day plan for an AI-native measurement product |

## Proposed Product

The strongest product opportunity is an **AI-native unified measurement layer**, rather than another last-click dashboard. It would:

- maintain a versioned registry of platform capabilities and metric definitions;
- validate UTM, click-ID, Pixel, Conversions API, and order data;
- reconcile platform-reported conversions against first-party business outcomes;
- design and analyze experiments for AI surfaces with limited reporting;
- measure paid AI, earned AI visibility, branded demand, and revenue together;
- calibrate MMM with causal experiments and expose uncertainty in every decision.

## Repository Principles

- Public claims are linked to current sources.
- Platform claims are distinguished from independent evidence.
- Hypothetical examples are labeled as simulations, not benchmarks.
- Attribution is not presented as causality.
- Private conversations and personal data are never assumed to be available to advertisers.

## Status

Research and product design are in progress. The next milestone is a small, reproducible prototype using synthetic event data and a geo-experiment workflow.

## License

MIT
