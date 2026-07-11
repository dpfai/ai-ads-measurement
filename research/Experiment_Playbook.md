# Incrementality Experiment Playbook

## Objective

An incrementality experiment estimates what advertising caused, not merely what happened after an ad interaction.

## Step 1: Define the Decision

Write the decision before selecting the design.

Example:

> Should the advertiser expand ChatGPT Ads spend if the incremental return on net revenue is above 1.25 with an acceptable downside risk?

Specify:

- primary outcome;
- guardrail metrics;
- decision threshold;
- eligible population;
- treatment definition;
- expected attribution delay;
- minimum detectable effect;
- planned test duration.

## Step 2: Select the Experimental Unit

| Unit | Best use | Main risk |
|---|---|---|
| User or account | Platform-supported random holdout | Identity loss and non-compliance |
| Geography | Privacy-safe, unclicked and offline effects | Spillover and low statistical power |
| Time block | Rapid switchback designs | Carryover and time-varying demand |
| Store or market | Retail and local services | Operational contamination |
| Page or content cluster | Earned AI visibility interventions | Platform-wide growth and crawl delay |

## Step 3: Power Analysis

Power analysis should use historical outcome variance, the number of available units, treatment allocation, expected effect, intra-unit correlation, and the realistic test duration.

Do not launch an underpowered experiment and interpret a non-significant result as evidence of no effect.

Required output:

- baseline outcome level;
- minimum detectable absolute and relative effect;
- assumed variance and correlation;
- required units and periods;
- expected spend and opportunity cost.

## Step 4: Validate the Design Before Launch

For geo experiments:

- check historical correlation and pre-trends;
- match on outcome level, trend, seasonality, and market size;
- exclude geographies with known launches or operational changes;
- estimate likely cross-border spillover;
- run placebo assignments;
- freeze the analysis plan.

For switchbacks:

- choose blocks longer than the expected carryover period;
- balance treatment across hour, weekday, and seasonality strata;
- avoid changing bids, creative, landing pages, and promotions simultaneously;
- predefine washout periods.

## Step 5: Monitor Execution

Monitor without repeatedly testing the primary outcome:

- treatment delivery and spend;
- assignment compliance;
- control contamination;
- event loss or reporting delay;
- material external shocks;
- sample-ratio mismatch;
- geography or time-block imbalance.

Any deviation should be logged before outcomes are analyzed.

## Step 6: Estimate the Effect

### Randomized Holdout

Use intention-to-treat as the primary estimate. Treatment-on-the-treated may be added when exposure compliance is measurable and assumptions are explicit.

### Geo Experiment

Depending on the design, use matched difference-in-differences, synthetic control, Bayesian structural time series, or a pre-period trained response model.

### Switchback

Regress the outcome on treatment with block fixed effects, seasonality controls, and standard errors appropriate for serial correlation.

## Step 7: Report for Decisions

Every result should include:

- incremental outcome and confidence or credible interval;
- relative lift;
- incremental spend;
- iROAS or cost per incremental outcome;
- probability of exceeding the decision threshold;
- pre-period fit and placebo results;
- sensitivity to exclusions and alternative specifications;
- operational deviations;
- external-validity limitations.

## Example Result Template

```text
Primary outcome: net revenue
Estimated incremental revenue: $___
95% interval: [$___, $___]
Incremental spend: $___
iROAS: ___
Probability iROAS > 1.25: ___%
Decision: expand / maintain / redesign / stop
```

## Common Invalid Designs

- comparing campaign converters with non-converters;
- treating a pre/post change as causal without a control;
- selecting test markets after viewing test-period outcomes;
- changing price or promotion only in treatment markets;
- excluding weak markets after randomization without a pre-specified rule;
- using platform-attributed conversions as the sole experimental outcome;
- reporting uplift without uncertainty or spend.

## Using Experiments to Calibrate MMM

Store the experimental estimand, time period, geography, media scope, outcome definition, and uncertainty. Calibration should respect that exact scope; a short-term conversion-lift estimate should not be treated as a universal lifetime revenue prior.
