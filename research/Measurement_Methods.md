# Measurement Methods for AI Advertising

## Purpose

No single method can answer every advertising question. This guide separates operational attribution, causal measurement, and portfolio planning so that each method is used for the decision it can support.

## Decision Matrix

| Business question | Preferred method | Supporting method | Typical latency |
|---|---|---|---|
| Is campaign delivery healthy? | Platform reporting | First-party reconciliation | Hours to days |
| Which observed touchpoints preceded conversion? | Multi-touch attribution | CRM path analysis | Days |
| Did the campaign cause additional outcomes? | Randomized or geo incrementality test | Brand and demand proxies | Weeks |
| How should the total budget change? | Experiment-calibrated MMM | Marginal response analysis | Monthly or quarterly |
| Is the brand visible in organic AI answers? | Versioned prompt panel | Referral logs | Daily or weekly |
| Did an AI visibility intervention work? | Matched-page or staggered experiment | Interrupted time series | Weeks to months |

## Attribution

Attribution distributes credit across recorded touchpoints. It is valuable for operational diagnostics but cannot determine whether a conversion would have happened without advertising.

### Appropriate Uses

- campaign and creative comparisons;
- landing-page diagnostics;
- conversion-path exploration;
- low-latency bidding and pacing signals;
- identifying assisted channels.

### Common Failure Modes

- treating last-click ROAS as causal ROI;
- comparing platforms with different lookback windows;
- combining view-through and click-through conversions without labels;
- ignoring direct and organic paths after an AI exposure;
- joining events with unstable identifiers;
- counting duplicate browser and server events.

## Incrementality

Incrementality estimates the difference between the observed outcome and the outcome that would have occurred without treatment.

For a randomized experiment:

```text
Incremental outcome = mean(Y | assigned treatment) - mean(Y | assigned control)
```

For a revenue campaign:

```text
iROAS = incremental revenue / incremental ad spend
```

The analysis should report uncertainty, sample size, treatment compliance, and the experiment's minimum detectable effect.

## Marketing Mix Modeling

MMM estimates channel contribution and response curves from aggregate time-series or geo-time data. It can capture unclicked and cross-device effects, but observational identification is weaker than randomization.

A useful specification should include:

- media spend, impressions, reach, or frequency;
- adstock or carryover;
- diminishing returns;
- geography and time effects;
- seasonality and holidays;
- pricing, promotions, and distribution;
- product launches and material public-relations events;
- macroeconomic and competitive controls;
- experimental results as priors or calibration targets.

Model fit alone is insufficient. A plausible model should also pass posterior predictive checks, holdout validation, sensitivity analysis, coefficient plausibility checks, and stability testing across refreshes.

## Brand and Demand Proxies

Branded search, direct traffic, category search, new-to-brand customers, and survey lift can detect upper-funnel movement. These signals should be used as outcomes in an experiment or controlled model rather than interpreted through a simple before-and-after comparison.

## AI Visibility

An AI visibility panel should use a stable prompt taxonomy:

- informational;
- category exploration;
- product comparison;
- high-intent recommendation;
- branded navigation;
- post-purchase support.

Each run should retain the prompt version, platform, model, geography, language, timestamp, response, citations, brand order, and sentiment. Model and interface changes create measurement breaks and must be versioned.

## Recommended Measurement Hierarchy

1. Validate delivery and event quality.
2. Reconcile first-party outcomes with platform reporting.
3. Use attribution for path diagnostics.
4. Run incrementality experiments for causal anchors.
5. Calibrate MMM for cross-channel planning.
6. Track organic AI visibility separately and model its downstream effects.

The hierarchy prevents a precise-looking but invalid attribution result from becoming a budget decision.
