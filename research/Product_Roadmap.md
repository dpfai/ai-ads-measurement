# Product Roadmap: AI-Native Unified Measurement

## Product Thesis

Advertisers do not need another dashboard that assigns every conversion to a click. They need a system that remains useful when AI-specific placements are hidden, influence produces no click, and paid and organic AI exposure move together.

The proposed product has three layers:

1. **Truth layer:** platform capabilities, metric definitions, event quality, and reconciliation.
2. **Causal layer:** experiment design and incrementality analysis.
3. **Decision layer:** paid-and-earned AI modeling and budget scenarios.

## Target Users

- marketing science and measurement teams;
- performance marketing leaders testing AI-native inventory;
- analytics engineering teams responsible for first-party data;
- agencies that need comparable reporting across clients and platforms;
- finance partners reviewing attributed versus incremental returns.

## Phase 1: Measurement Readiness MVP

### Inputs

- platform delivery exports;
- landing-page and product analytics;
- CRM and order outcomes;
- campaign taxonomy and attribution settings.

### Capabilities

- versioned platform-capability registry;
- UTM and click-ID audit;
- Pixel/server-event deduplication checks;
- spend and revenue reconciliation;
- paid, organic referral, and earned visibility classification;
- metric-definition and attribution-window catalog.

### Output

A readiness report that identifies which decisions the available data can and cannot support.

## Phase 2: Incrementality Lab

### Capabilities

- experiment intake and decision framing;
- user, geo, store, page, and switchback design templates;
- power analysis and unit selection;
- geo matching and pre-trend diagnostics;
- immutable analysis plans;
- causal estimates, uncertainty, placebo tests, and sensitivity analysis;
- platform ROAS versus causal iROAS comparison.

### Output

A reproducible experiment package with a decision recommendation and machine-readable calibration result.

## Phase 3: Unified Decision System

### Inputs

- paid AI delivery;
- earned AI visibility panel;
- AI referral sessions;
- branded and category search;
- other paid and owned media;
- revenue, margin, and LTV;
- experiment calibration results.

### Capabilities

- experiment-calibrated Bayesian MMM;
- direct and indirect contribution estimates;
- marginal response curves;
- uncertainty-aware budget scenarios;
- model refresh and stability monitoring;
- explanation layer for differences among attribution, experiments, and MMM.

## 90-Day Build Plan

### Days 0–30

- finalize the common event model;
- create capability records for OpenAI, Google, Amazon, and Perplexity;
- generate a synthetic but realistic demonstration dataset;
- implement taxonomy, deduplication, and reconciliation checks;
- publish an example readiness report.

### Days 31–60

- implement geo-experiment power analysis and matching;
- add pre-trend, placebo, and spillover diagnostics;
- build a standardized causal result object;
- demonstrate platform ROAS versus iROAS with synthetic treatment data.

### Days 61–90

- add a versioned AI visibility prompt panel;
- join paid delivery, visibility, referral, demand, and outcome data;
- calibrate a small Meridian model with the experiment result;
- publish uncertainty-aware budget scenarios;
- document the end-to-end workflow as a portfolio case study.

## Success Metrics

- more than 90% of clickable AI ad traffic has valid campaign taxonomy;
- conversion-event duplication and order-value differences are quantified;
- every platform result carries a metric definition and attribution window;
- at least one adequately powered incrementality analysis is reproducible;
- paid AI, organic AI referral, and earned AI visibility remain separable;
- all causal and model outputs include uncertainty;
- a new analyst can reproduce the demonstration from documented inputs.

## Explicit Non-Goals

- reconstructing private user conversations;
- presenting last-click ROAS as causal truth;
- claiming an AI Overview placement field that Google does not expose;
- treating organic brand mentions as paid impressions;
- presenting synthetic examples as industry benchmarks;
- optimizing a budget before validating input quality.

## Portfolio Deliverable

The strongest hiring artifact is an end-to-end, reproducible case study:

1. ingest synthetic platform and first-party data;
2. surface measurement gaps;
3. design a powered geo experiment;
4. estimate incremental value;
5. calibrate MMM with the experiment;
6. recommend a budget scenario with uncertainty;
7. explain why attribution, incrementality, and MMM disagree.

That workflow demonstrates product judgment, causal inference, analytics engineering, and stakeholder communication in one project.
