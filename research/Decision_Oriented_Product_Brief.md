# Decision-Oriented Research and Product Brief: AI Advertising Measurement

**Decision date:** July 11, 2026  
**Recommendation:** Build **AI Lift Lab**, a measurement-readiness and geo-incrementality workflow for AI advertising surfaces.  
**MVP decision:** Proceed with a 10-week build, gated on recruiting two design partners with geo-level outcomes and at least eight weeks of pre-period data.

## 1. Executive decision

AI advertising has created a real decision problem, but not yet a clean software category. Advertisers can buy conversational inventory in ChatGPT, receive prompt-level closed-loop reporting from Amazon, and appear in Google AI Overviews without being able to isolate that placement in reporting. Across all three, platform-attributed ROAS does not answer the budget question: **what additional business outcome did this spend cause?**

The recommended MVP is **AI Lift Lab**, a guided product that:

1. determines whether an AI-media question is measurable with the data available;
2. reconciles platform delivery with first-party business outcomes;
3. designs a powered geo holdout or matched-market test;
4. estimates incremental revenue, iROAS, uncertainty, and a budget recommendation; and
5. exports a reproducible evidence package.

This is narrower than a unified measurement platform and more valuable than a data-quality dashboard. The wedge is the hard case: new AI surfaces with blended or incomplete reporting. The underlying experiment engine remains useful as platforms and placements change.

### Why this direction wins

| Criterion | Weight | Readiness truth layer | AI Lift Lab | Paid + earned unified model |
|---|---:|---:|---:|---:|
| Customer value | 35% | 3.5 | **4.5** | 4.5 |
| Defensibility | 25% | 2.5 | **4.0** | 4.0 |
| Technical feasibility in 10 weeks | 25% | **4.5** | 4.0 | 2.0 |
| Hiring signal | 15% | 3.0 | **5.0** | 4.5 |
| **Weighted score / 5** | 100% | **3.50** | **4.35** | **3.75** |

Scores are product judgments, not market survey results. They should be updated after customer discovery and pilot use.

## 2. Research basis and limits

This brief synthesizes the repository's measurement framework, data architecture, experiment playbook, and platform research, then checks time-sensitive claims against current public documentation. It is desk research, not primary customer research. Customer problems below are hypotheses supported by product behavior and competitive offerings; they must be validated in interviews.

Evidence labels:

- **Documented:** directly supported by a platform or vendor source.
- **Inferred:** a reasoned implication of documented product behavior.
- **Hypothesis:** a proposed customer or market claim requiring interviews or usage data.

## 3. Customer and buying problem

### Beachhead customer

The initial customer is a U.S. consumer brand or agency measurement team with:

- at least $250,000 in monthly digital media spend;
- active or planned spend on ChatGPT Ads, Google campaigns eligible for AI surfaces, or Amazon Sponsored Prompts;
- daily or weekly revenue, lead, or order outcomes by geography;
- authority to change spend or suppress media in selected markets; and
- an analyst or analytics engineer who can provide platform and first-party exports.

The primary user is a marketing science or growth analytics lead. The economic buyer is the VP of Growth, Head of Performance Marketing, or agency measurement lead. Finance is an approver when the output changes budget.

### Jobs to be done

| Job | Current workaround | Failure mode | Product opportunity |
|---|---|---|---|
| Decide whether to scale a new AI ad channel | Trust platform ROAS or compare pre/post revenue | Attribution is mistaken for causality | Estimate iROAS against a pre-set threshold |
| Explain why platform and finance totals disagree | Spreadsheet joins across ad exports, analytics, and orders | Duplicate events, different windows, gross/net mismatch | Reconciliation with explicit definitions |
| Measure a placement that is not separately reported | Treat blended campaign results as the AI result | Surface effect is not identifiable | Test the controllable media treatment and label the estimand honestly |
| Capture unclicked or cross-device effects | Last-click analytics and referral traffic | Influence disappears when no click is observed | Use aggregate first-party outcomes in a geo experiment |
| Get a test approved | Ad hoc power calculations and analyst slides | Underpowered tests and post-hoc decisions | Guided design, frozen analysis plan, and downside risk |
| Defend a budget recommendation | Point estimate copied into a deck | Uncertainty and assumptions disappear | Decision memo with intervals and probability of clearing hurdle |

### Problem ranking

1. **No trusted causal answer for budget allocation.** Documented competitor positioning from Measured, Haus, Northbeam, and Rockerbox indicates that incrementality is already a purchased job, not merely an academic concern.
2. **AI-surface observability is inconsistent.** Google does not expose AI Overview-specific segmented reporting, while Amazon exposes prompt-level delivery and sales. A universal connector cannot pretend these schemas are equivalent.
3. **Platform and first-party outcomes do not reconcile.** Attribution windows, view-through rules, identity loss, duplicates, refunds, and currency handling produce different totals.
4. **Experiment operations require specialist labor.** Power, market selection, contamination checks, pre-trends, placebos, and serial correlation are easy to mishandle.
5. **Paid and earned AI influence overlap.** This matters strategically, but it is a later modeling problem because organic AI exposure is not yet observed with the reliability needed for a first causal product.

### Discovery plan before full build

Conduct 12 structured interviews: four brand measurement leads, three performance leaders, three agency measurement leads, and two finance partners. Ask for the last actual AI-media budget decision, the artifacts used, the unresolved disagreement, available geo controls, and willingness to suppress spend. Do not ask whether the concept sounds useful.

Proceed only if at least:

- 8 of 12 describe a live scale/stop/reallocate decision;
- 5 can provide geo outcomes and platform delivery exports;
- 3 are willing to run a holdout or matched-market test; and
- 2 agree to a design partnership with a named decision date.

## 4. Platform data availability and implications

### What these AI advertising products are

- **ChatGPT Ads** are paid placements shown separately below relevant ChatGPT responses. They use conversational context for relevance, but advertisers do not receive users' private conversations. The advertiser creates a native ChatGPT campaign rather than buying ordinary search inventory.
- **Google AI Overviews** are generated summaries that appear in Google Search. Existing Search, Shopping, and Performance Max ads can be placed above, below, or inside an AI Overview. An **AI Overview placement** means the particular ad appearance within that generated Search experience; it is not a separate campaign type an advertiser can buy.
- **Amazon Sponsored Prompts** are AI-generated, sponsored prompts attached to Sponsored Products or Sponsored Brands campaigns. Clicking one can open a product conversation in Amazon's shopping experience. Amazon reports performance at the individual-prompt level.

### What “AI-only geo test” means

An **AI-only geo test** is a geographic experiment in which the paid AI treatment itself—not a broader parent campaign—is eligible in treatment markets and withheld from control markets:

```text
Treatment DMAs: AI ad campaign eligible
Control DMAs:   same AI ad campaign ineligible
Other material marketing conditions: held comparable
Outcome: first-party revenue, orders, leads, or margin by DMA
```

This is stricter than ordinary geo analysis. Matching geographies does not create an experiment; the platform must provide a geographic control that creates materially different AI-ad exposure. The causal claim must match that control.

Current feasibility differs by platform:

| Platform | AI treatment independently controllable by geo? | Defensible claim |
|---|---|---|
| ChatGPT Ads | **Yes in principle.** Ads Manager Beta documents campaign-level U.S. targeting for supported states, cities, DMAs, and ZIP codes. | Incremental effect of making the defined ChatGPT Ads campaign eligible in treatment geographies |
| Google AI Overview placement | **No.** The underlying Search/PMax campaign can use location targeting, but the AI Overview placement cannot be exclusively targeted, excluded, or separately reported. | Effect of the whole geographically varied Search/PMax campaign—not AI Overview placement lift |
| Amazon Sponsored Prompts | **Not established by current public documentation.** Prompt-level reporting and pause controls exist, but independent DMA-level prompt treatment has not been documented. | Do not promise an AI-only geo claim until a real account or written platform confirmation establishes the control |

OpenAI's targeting documentation is important new evidence: [Create Campaigns for ChatGPT](https://help.openai.com/en/articles/20001210-create-campaigns-for-chatgpt) explicitly lists supported U.S. state, city, DMA, and ZIP targeting. Public [ChatGPT Ads reporting documentation](https://help.openai.com/en/articles/20001214-measure-results) currently describes campaign, ad-group, and ad reporting, but does not clearly document a geographic delivery breakdown. For a pilot, one campaign per DMA or DMA group would make campaign-level delivery auditable; the team should still confirm location semantics, exclusions, and reporting with the live account before freezing a test.

| Surface | Advertiser-observable data | Missing or constrained | Measurement implication |
|---|---|---|---|
| ChatGPT Ads | Aggregate impressions, clicks, spend, CTR, average CPC/CPM, conversions; static URL parameters; Pixel and conversion measurement; supported U.S. state, city, DMA, and ZIP campaign targeting | Private conversations; public documentation does not clearly establish a geo reporting dimension or generally available user-level holdout | A ChatGPT-only DMA experiment is feasible in principle if delivery, exclusions, and first-party DMA outcomes pass readiness checks |
| Google AI Overviews | Existing Search, Shopping, Performance Max, and App campaign reporting; ads in AI Overviews count as Top Ads | Cannot exclusively target or opt out; no AI Overview-specific segment | Do not claim placement ROI. Estimate the effect of a controllable campaign or media policy, with the surface labeled blended |
| Amazon Sponsored Prompts | Prompt text, associated ad, impressions, clicks, CTR, CPC, spend, sales, ACOS, ROAS, seven-day orders and units; console and API access | Platform controls identity and attribution; reporting remains platform-attributed | Best operational data and a strong reconciliation case; causal calibration still adds value |
| Perplexity | Earned referrals and brand visibility observable through first-party logs and prompt panels | No scalable paid inventory after its ad experiment ended, based on repository research | Exclude from paid connector MVP; retain as an organic source classification |
| Microsoft Copilot and other emerging surfaces | Campaign-level data may exist through parent ad systems | Standalone conversational-placement schemas are not consistently documented | Add only after schema inspection with a real account; never promise inferred fields |

Primary platform evidence:

- OpenAI documents current Ads Manager Beta metrics and conversion measurement in [Ads in ChatGPT: The Basics](https://help.openai.com/en/articles/20001207-ads-in-chatgpt-the-basics).
- Google states that AI Overview ads cannot be targeted or opted out of and do not receive segmented reporting in [About Ads and AI Overviews](https://support.google.com/google-ads/answer/16297775).
- Amazon documents prompt-level metrics and API availability in [Sponsored Products prompts and Sponsored Brands prompts](https://advertising.amazon.com/en-gb/resources/whats-new/unboxed-2025-sponsored-products-and-sponsored-brands-prompts).

### The core measurement gap

The data ladder breaks between attributed outcome and causal decision:

```text
Platform delivery -> observed click/conversion -> first-party outcome
                                             X
                                      counterfactual outcome
```

The product should not attempt to fill the break with a more elaborate attribution rule. It should create exogenous variation, measure business outcomes outside the platform, and report the uncertainty of the difference.

## 5. Competitive landscape

### Competitor groups

| Group | Examples | Strength | Gap available to the MVP |
|---|---|---|---|
| Incrementality-first suites | Measured, Haus | Automated experiments, expert services, causal positioning | Broad enterprise scope; AI-surface observability and estimand honesty are not the explicit wedge |
| Unified measurement suites | Rockerbox, Northbeam | Connectors, attribution, MMM, testing, established workflows | Risk of treating AI as another channel label; heavier onboarding |
| Platform-native measurement | OpenAI Ads Manager, Google Ads, Amazon Ads/AMC | Lowest-latency delivery data and native identity | Walled-garden attribution; cross-platform and finance reconciliation remain incomplete |
| Open-source methods | GeoLift, CausalImpact-style methods, Meridian | Transparent and flexible | Requires specialist implementation; not a decision workflow |
| AI visibility tools | Profound, Scrunch and similar answer-engine tools | Prompt panels, citations, earned visibility | Descriptive visibility is not paid-media incrementality |

Public vendor pages confirm that the broad category is crowded: [Measured](https://www.measured.com/incrementality-testing/) offers geo and first-party split tests plus MMM calibration; [Haus](https://www.haus.io/) positions around causal marketing and incrementality; [Northbeam](https://www.northbeam.io/products/incrementality) offers end-to-end incrementality; and [Rockerbox](https://www.rockerbox.com/) combines attribution, MMM, and testing.

### Defensible wedge

“Incrementality” alone is not defensible. The initial moat must be accumulated workflow and evidence:

1. a versioned registry of what each AI surface does and does not expose;
2. an estimand compiler that translates a business question and available controls into an honest test claim;
3. reusable data-quality fingerprints and reconciliation mappings;
4. a growing library of pre-period geo characteristics and test diagnostics; and
5. eventually, cross-customer priors and benchmarks only where consent, comparability, and privacy permit.

The product should compete on **time from disputed dashboard to defensible decision**, not on the number of dashboard charts.

## 6. Three product directions

### Direction A: AI Measurement Truth Layer

Ingest platform, analytics, and order exports; classify paid versus organic AI traffic; catalog metric definitions; detect UTM gaps, duplicates, delays, and revenue mismatches; issue a readiness report.

- **Value:** removes operational ambiguity and supports every later analysis.
- **Weakness:** quality checks are easy for data platforms and agencies to absorb.
- **Best use:** onboarding layer inside the recommended product, not the whole company.

### Direction B: AI Lift Lab — recommended

Turn a budget question into a measurable estimand, audit required data, design a geo experiment, monitor execution, estimate incremental business value, and issue a decision.

- **Value:** directly answers scale, maintain, redesign, or stop.
- **Defensibility:** compounds platform capability history, test designs, and operational learnings.
- **Feasibility:** can begin with CSV uploads and one robust matched-geo method.
- **Hiring signal:** demonstrates product judgment, causal inference, analytics engineering, uncertainty communication, and responsible AI-data boundaries.

### Direction C: Paid + Earned AI Decision Model

Join paid delivery, prompt-panel visibility, AI referrals, branded search, other media, and revenue in an experiment-calibrated MMM.

- **Value:** strongest long-term executive story and budget scope.
- **Weakness:** too many weakly identified inputs, long data requirements, and substantial connector/model-validation work for an MVP.
- **Best use:** expansion after repeated causal tests create calibration anchors.

## 7. MVP product brief: AI Lift Lab

### Product promise

**For marketing teams testing AI advertising, AI Lift Lab turns incomplete platform reporting and first-party outcomes into a reproducible incremental-return decision—with explicit limits on what the test can claim.**

### Primary use case

> Should we expand, maintain, redesign, or stop a defined AI-media treatment if its incremental return on net revenue is above our hurdle rate?

The treatment must be controllable. For Google AI Overviews, the claim is about the eligible campaign or spend policy—not the unobservable AI Overview placement alone.

The recommended first pilot is therefore a **ChatGPT Ads DMA lift test**, not a Google AI Overview test. Google remains useful as the canonical “not identifiable at the AI-placement level” case, and Amazon remains gated on verification of account-level geographic controls.

### MVP scope

#### P0: required for pilot

1. **Decision intake**
   - channel/surface and treatment definition;
   - primary outcome, net/gross basis, decision threshold, test dates;
   - unit, eligibility, guardrails, expected lag, and known interventions.
2. **CSV ingestion and mapping**
   - platform delivery by date and geo;
   - first-party outcome by date and geo;
   - geo metadata and optional covariates;
   - mapping preview, validation, and saved schema.
3. **Readiness gate**
   - required-field coverage, missing dates, duplicates, timezone/currency consistency;
   - pre-period length, outcome sparsity, number of usable geos;
   - platform capability warning and estimand label;
   - result: ready, ready with limitations, or not identifiable.
4. **Design and power**
   - matched-market selection using pre-period level, trend, seasonality, and covariates;
   - treatment/control allocation and exclusions;
   - minimum detectable effect, expected spend, duration, and power;
   - pre-trend fit, placebo assignments, and spillover checklist.
5. **Frozen analysis plan**
   - immutable version, assumptions, exclusions, outcome transform, model, and decision rule;
   - downloadable JSON and human-readable summary.
6. **Experiment monitoring**
   - spend delivery, missing outcomes, contamination annotations, balance, and deviations;
   - no repeated significance testing of the primary outcome.
7. **Results and decision**
   - incremental outcome, relative lift, incremental spend, iROAS or incremental CAC;
   - 80% and 95% intervals; probability of clearing hurdle;
   - pre-period fit, placebo distribution, and sensitivity to exclusions;
   - decision: expand, maintain, redesign, stop, or inconclusive.
8. **Evidence export**
   - PDF/HTML memo, analysis-plan JSON, tidy result CSV/JSON, and reproducible run manifest.

### Decision-readiness gates

Readiness is not one average score. It is a series of hard gates: strong data quality cannot compensate for a treatment the platform cannot control, and excellent matching cannot rescue an experiment whose minimum detectable effect is larger than any commercially meaningful outcome.

| Gate | Metric or evidence | Initial pilot rule |
|---|---|---|
| Treatment control | AI treatment can be turned on, off, increased, or reduced at the experimental unit | Required; otherwise route to another design or descriptive monitoring |
| Delivery observability | Impressions or spend can verify treatment contrast at the assigned unit or via unit-specific campaigns | Required before causal reporting |
| First-party outcome coverage | Expected geo-date rows present and outcome definition stable | Target at least 95%; material gaps fail readiness |
| Outcome maturity | Conversion, refund, or lead-quality window has elapsed | Analysis blocked until the predefined maturity date |
| Pre-period adequacy | Stable historical outcome by unit | Normally at least 8–12 weeks; longer for seasonal businesses |
| Usable units | Independent geographies with adequate outcome volume | Determined by power, not a universal count; 20–30+ is preferable for a conventional geo design |
| Pre-period fit | Holdout prediction error, matched correlation, and residual stability | Threshold fixed in the pilot simulation protocol before live results |
| Statistical power | Minimum detectable effect (MDE) under historical variance and planned duration | MDE must be no larger than the smallest incremental outcome that would change the decision |
| Treatment contrast | Difference in eligible AI spend or impressions between treatment and control | Large and sustained enough to meet the powered design |
| Contamination and spillover | AI delivery in control; cross-market customers, travel, media, or fulfillment | Must be acceptably low or explicitly modeled and sensitivity-tested |
| Concurrent changes | Promotions, prices, launches, distribution, creative, or other media differing by arm | No unplanned treatment-only change |
| Decision precision | Expected interval and probability relative to the hurdle rate | Must be capable of producing an actionable expand/maintain/stop result, not only a noisy point estimate |

The most useful planning rule is decision-relative MDE:

```text
minimum economically meaningful incremental revenue
    = planned incremental spend × decision iROAS threshold

decision-capable only if
    experiment MDE <= minimum economically meaningful incremental revenue
```

The implementation should return one of four verdicts:

- **Ready:** the platform control, data, and expected precision can support the stated decision.
- **Ready with limitations:** a broader treatment is measurable, but the requested surface-specific claim is not.
- **Not yet powered:** the treatment is controllable, but more units, time, spend contrast, or outcome volume is required.
- **Not identifiable:** no observable untreated counterfactual exists for the requested claim.

### Experiment-design router

The product must select the design from the control the platform actually provides:

| Available control | Valid design | Example |
|---|---|---|
| User or account suppression | Randomized holdout | Platform randomly withholds an AI ad campaign from eligible users |
| State, DMA, city, or ZIP eligibility | Geo experiment | ChatGPT campaign targets treatment DMAs only |
| Independent campaign pause | Randomized switchback | AI campaign alternates on/off in balanced time blocks |
| Randomized or exogenous rollout | Staggered experiment | AI treatment launches to comparable units in a precommitted order |
| Broader parent-campaign geo control only | Parent-campaign geo experiment | Google Search/PMax varied by geo; claim applies to the whole campaign, not AI Overview placement |
| No controllable and observable variation | Reconciliation and descriptive monitoring | Report delivery, referrals, demand proxies, and first-party outcomes without causal iROAS |

### ChatGPT Ads DMA pilot design

1. Obtain 12–26 weeks of first-party daily net revenue, orders, or qualified leads by DMA.
2. Exclude markets with planned launches, distribution changes, insufficient volume, or unacceptable spillover.
3. Match DMA pairs using outcome level, trend, weekly seasonality, size, historical media, and relevant business covariates—using pre-test data only.
4. Randomly assign one DMA in each retained pair to treatment.
5. Create ChatGPT Ads campaigns that target treatment DMAs only. Prefer one campaign per DMA when the platform does not expose a geographic delivery report.
6. Keep control DMAs ineligible for the ChatGPT campaign while holding other material marketing conditions comparable.
7. Freeze the estimand, MDE, dates, exclusions, estimator, maturity lag, and decision threshold before launch.
8. Monitor spend/impression delivery, control contamination, missing outcomes, spillover indicators, and external shocks.
9. Estimate intention-to-treat lift from assignment, using first-party outcomes—not platform-attributed conversions—as the primary endpoint.
10. Report incremental outcome, iROAS, intervals, probability above the hurdle, placebos, sensitivities, and an inconclusive result when warranted.

Before the first live test, confirm in the advertiser account or with OpenAI Ads support how location is determined, whether exclusions are supported, how overlapping locations resolve, whether a geo reporting dimension exists, and whether targeted DMAs can receive adequate inventory.

#### P1: after two successful pilots

- scheduled Google, OpenAI, and Amazon connectors;
- difference-in-differences and switchback design option;
- platform-attributed ROAS versus causal iROAS waterfall;
- collaboration, approvals, and experiment calendar;
- experiment result formatted as an MMM calibration input.

#### Explicit non-goals

- user-level identity graph or private-conversation access;
- AI Overview placement attribution;
- real-time campaign bidding;
- general multi-touch attribution;
- production MMM or budget optimizer;
- earned AI prompt monitoring;
- causal claims when the design fails pre-specified quality gates.

### Critical user flow

```text
Frame decision
  -> upload and map data
  -> receive readiness/identifiability verdict
  -> compare powered designs
  -> approve and freeze plan
  -> run and monitor treatment
  -> analyze after maturity date
  -> issue budget decision and evidence package
```

### Functional acceptance criteria

| Capability | Acceptance criterion |
|---|---|
| Mapping | User maps a standard three-file pilot dataset without code in under 20 minutes |
| Validation | Duplicate keys, missing dates, negative spend, currency mismatch, and incomplete geo coverage are surfaced before design |
| Honesty | Google blended data is labeled `surface = unknown/blended`; UI never names the estimate “AI Overview lift” |
| Power | Given frozen assumptions, repeated runs return identical MDE, duration, and allocation |
| Plan | Every result references a hash of the immutable analysis plan and input snapshot |
| Estimation | Synthetic null, known-lift, and contamination fixtures recover expected behavior within pre-set tolerances |
| Uncertainty | No causal result appears without an interval and probability against the decision threshold |
| Reproducibility | A second analyst can regenerate the result from the exported manifest |
| Privacy | Raw customer identifiers are neither required nor accepted in the geo MVP |

## 8. Technical specification

### Architecture

```text
CSV upload / connector
        |
schema mapping + validation
        |
immutable raw snapshots ---- capability + metric registry
        |
normalized geo-day tables
        |
readiness and power engine
        |
frozen experiment plan
        |
monitoring + causal estimator
        |
result object -> decision UI -> evidence export
```

### Minimum data contracts

`delivery_geo_day`

```text
date, platform, account_id, campaign_id, geo_id,
surface, impressions, clicks, spend, currency,
attribution_window, metric_definition_version
```

`outcome_geo_day`

```text
date, geo_id, outcome_name, gross_value, net_value,
orders_or_leads, currency, source_system, maturity_date
```

`experiment_plan`

```text
experiment_id, version, created_at, decision_question,
treatment_definition, estimand, unit_type, assignment,
pre_period, test_period, outcome_definition, covariates,
exclusions, power_assumptions, estimator, decision_rule,
platform_capability_version, input_snapshot_hash, plan_hash
```

`experiment_result`

```text
experiment_id, plan_hash, analysis_timestamp,
incremental_outcome, lower_80, upper_80, lower_95, upper_95,
relative_lift, incremental_spend, iroas_or_icac,
probability_above_threshold, prefit_score, placebo_rank,
sensitivity_status, deviations, recommendation
```

### Statistical implementation

Use one primary method in the MVP: matched geo pairs with a pre-period trained outcome model and treatment-period aggregated effect. Implement intention-to-treat on assigned geos. Use block bootstrap or a Bayesian posterior appropriate to the estimator for uncertainty; choose one before pilot analysis and validate coverage in simulation.

Required safeguards:

- no market selection using treatment-period outcomes;
- no silent exclusion after plan freeze;
- regularization and matching parameters stored in the plan;
- placebo-in-time and placebo-assignment checks;
- outcome maturity enforced before analysis;
- serial correlation respected in intervals;
- sensitivity result shown, not buried in logs;
- “inconclusive” is a valid first-class outcome.

### Suggested implementation stack

- Python analysis package with typed data models and deterministic seeds;
- DuckDB or Postgres for normalized pilot data;
- object storage for immutable upload snapshots;
- thin web interface for intake, mapping, design review, and results;
- queued analysis jobs with run manifests and structured logs;
- generated HTML report first; PDF export after the core workflow is stable.

The analysis package should be independently executable from the interface. This keeps the evidence reproducible and makes the portfolio artifact credible.

## 9. Delivery plan

### Weeks 1–2: evidence foundation

- finalize schemas and capability registry;
- create synthetic null, positive-lift, spillover, and broken-data fixtures;
- implement upload, mapping, validation, and readiness verdict;
- recruit design partners and obtain de-identified sample schemas.

**Exit:** two partner datasets map to the normalized geo-day contract; broken fixtures fail with actionable messages.

### Weeks 3–5: design engine

- implement geo eligibility, matching, power, and allocation;
- build pre-trend and placebo diagnostics;
- implement plan freeze, versioning, and hashes;
- review statistical design with an external causal-inference practitioner.

**Exit:** simulation study demonstrates pre-specified false-positive and interval-coverage tolerances.

### Weeks 6–7: monitoring and analysis

- delivery/compliance monitoring;
- primary estimator and uncertainty;
- sensitivity and exclusion reruns labeled against frozen plan;
- causal result object.

**Exit:** known synthetic effects are recovered; null fixture yields no systematic positive recommendation.

### Weeks 8–9: decision experience

- results page and platform-versus-first-party reconciliation;
- hurdle probability and recommendation logic;
- evidence package and rerun manifest;
- usability sessions with both design partners.

**Exit:** a measurement lead can explain the decision and its limits without analyst narration.

### Week 10: pilot release

- security/privacy review;
- end-to-end reproducibility test by a second analyst;
- pilot runbook, support model, and incident checklist;
- publish the synthetic case study.

**Exit:** one live experiment plan is frozen for each design partner, or the project stops and records why the data/control assumptions failed.

## 10. Success metrics and kill criteria

### North-star metric

**Number of qualified AI-media budget decisions completed with a frozen plan, causal estimate, and documented action.**

### Pilot metrics

- time from valid upload to approved design: under two business days;
- analyst setup time: under two hours after mapping;
- 100% of results tied to a plan and input hash;
- 100% of causal outputs include uncertainty and an estimand label;
- at least one of two partners changes or affirms a budget based on the result;
- partner would pay at least $15,000 for a supported test or sign an annual pilot LOI.

### Kill or pivot criteria

Stop or reposition the MVP if, after 12 interviews and two onboarding attempts:

- fewer than three prospects can or will manipulate spend geographically;
- outcome volume makes a useful MDE unattainable for the beachhead segment;
- AI spend is too small to justify a standalone decision;
- buyers prefer an agency service and will not use or pay for repeatable software; or
- established vendors can already answer the same AI-surface question with equal transparency and materially lower switching cost.

If geo control is the blocker but time control is feasible, pivot to a switchback workflow. If AI spend size is the blocker, sell the same engine as an “emerging channels” lab and keep AI as the showcase use case.

## 11. Go-to-market and pricing hypothesis

Start service-assisted. Sell a fixed-scope **AI Measurement Decision Sprint**: readiness audit, experiment design, monitoring, analysis, and executive memo. Hypothesized pilot price: $15,000–$30,000 per test, credited toward an annual subscription. The price is intentionally a test; no public pricing evidence establishes the correct level.

Acquire customers through agencies and measurement leaders already testing ChatGPT Ads or managing Google campaigns exposed to AI Overviews. The strongest lead magnet is not a generic benchmark report; it is an interactive readiness assessment that tells a buyer whether their proposed claim is identifiable.

Land with one disputed AI channel decision, expand to repeated emerging-channel tests, then add experiment-calendar governance and MMM calibration exports.

## 12. Risks and mitigations

| Risk | Consequence | Mitigation |
|---|---|---|
| AI-specific spend remains too small | Tests cannot detect an economic effect | Target larger brands/agencies; frame treatment at controllable campaign level; broaden later to emerging channels |
| Google surface is not separately observable | Product overclaims placement lift | Compile the estimand from controllable treatment; force `unknown/blended` labeling |
| Too few or heterogeneous geos | Low power or poor controls | Readiness gate, longer pre-period, store/time alternatives, and a valid “not measurable” verdict |
| Promotions or product launches contaminate tests | Biased estimates | Intake calendar, exclusions before freeze, annotations, sensitivity analysis |
| Competitors add AI templates | Feature differentiation narrows | Accumulate capability history, schema mappings, test evidence, and workflow integrations |
| Service burden dominates | Low software margins | Standardize schemas, diagnostics, plan objects, and evidence exports before adding connectors |
| Buyers want certainty | Pressure to hide inconclusive results | Pre-commit decision rules and position downside-risk clarity as the product |
| Privacy or small-cell exposure | Customer and regulatory harm | Geo aggregation, minimum cell rules, no raw identities, retention limits, role-based access |

## 13. Why this is the strongest hiring artifact

AI Lift Lab demonstrates more than model implementation. It shows the ability to identify an emerging customer problem, reject invalid platform claims, define a narrow wedge in a crowded category, build a trustworthy data contract, operationalize causal inference, communicate uncertainty, and connect analysis to an actual budget action.

The finished portfolio case should include:

1. a synthetic but realistic platform and first-party dataset;
2. a deliberately broken ingestion case and readiness verdict;
3. a frozen, powered geo experiment plan;
4. a simulated execution with contamination and reporting delay;
5. platform-attributed ROAS versus causal iROAS;
6. sensitivity and placebo evidence;
7. a decision memo with an explicit claim boundary; and
8. a one-command reproducible analysis.

## Final recommendation

Build Direction B, **AI Lift Lab**, with Direction A embedded as its readiness gate. Do not begin with the full paid-and-earned model. The MVP should earn the right to model the portfolio by first producing repeated, defensible causal anchors.

The immediate next action is customer validation, not additional feature design: recruit two design partners, obtain their de-identified geo schemas, and attempt to freeze two real analysis plans. If that cannot be done, the product thesis has failed early and cheaply.
