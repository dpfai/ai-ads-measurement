# Data Architecture for AI Ads Measurement

## Design Goals

The architecture should preserve raw evidence, support multiple attribution models, distinguish paid and organic AI exposure, and make every reported metric reproducible.

## Logical Data Flow

```text
Platform delivery data ───────┐
Landing and product events ───┤
CRM and order outcomes ───────┼──> normalized event layer ──> reconciliation and QA
AI visibility observations ───┤                                  │
Experiment assignments ───────┘                                  ├──> attribution
                                                                  ├──> incrementality
                                                                  └──> calibrated MMM
```

## Core Tables

### `ad_delivery`

One row per platform reporting grain.

| Field | Description |
|---|---|
| `event_date` | Reporting date in the account timezone |
| `platform` | OpenAI, Google, Amazon, or another source |
| `surface` | ChatGPT, Search, AI Overview, Sponsored Prompt, or unknown/blended |
| `account_id` | Stable advertiser account identifier |
| `campaign_id` | Platform campaign identifier |
| `ad_group_id` | Platform ad-group identifier |
| `creative_id` | Platform creative identifier |
| `geo_id` | Reporting geography where available |
| `impressions` | Platform-defined impressions |
| `clicks` | Platform-defined valid clicks |
| `spend` | Spend in original currency |
| `metric_definition_version` | Versioned platform definition set |

The `surface` field must be `unknown/blended` when the platform does not expose a reliable AI placement dimension. It should never be inferred from wishful naming conventions.

### `touchpoint`

One row per first-party observed visit or ad interaction.

```text
touchpoint_id
pseudonymous_person_id
session_id
timestamp_utc
source / medium / campaign / content
platform_click_id
landing_url
referrer
consent_state
```

### `business_outcome`

One row per lead, purchase, subscription, renewal, return, or cancellation.

```text
outcome_id
pseudonymous_person_id
outcome_type
timestamp_utc
gross_value
net_value
currency
order_status
source_system
```

Gross and net revenue should remain separate so returns and cancellations do not inflate ROAS.

### `visibility_observation`

Stores earned AI visibility rather than paid delivery.

```text
observation_id
prompt_panel_version
prompt_id
platform
model_version
geo / language
timestamp_utc
brand_present
brand_position
citation_present
recommendation_sentiment
response_hash
```

### `experiment_assignment`

Stores the intended treatment before outcomes occur.

```text
experiment_id
unit_id
unit_type
assignment
assignment_timestamp
eligibility_version
stratum
```

Assignment data must be immutable. Treatment exposure and compliance belong in a separate table.

## Metric Registry

Every externally supplied metric should have metadata:

- source and API version;
- business definition;
- numerator and denominator;
- attribution window;
- click-through versus view-through eligibility;
- timezone and currency;
- known restatements or backfills;
- first and last valid date.

This registry prevents the same label, such as “conversion,” from silently representing different events across platforms.

## Data-Quality Controls

### Collection

- UTM completeness and taxonomy validity;
- click-ID capture rate;
- Pixel and server-event coverage;
- schema drift and missing dimensions;
- delayed or partial platform exports.

### Identity and Deduplication

- shared event IDs for browser and server copies;
- deterministic joins before probabilistic matching;
- documented identity lookback windows;
- duplicate order and lead detection;
- cross-device match-rate monitoring.

### Financial Reconciliation

- platform spend versus invoices;
- attributed revenue versus order-system revenue;
- gross versus net revenue;
- currency conversion source and date;
- refunds, chargebacks, and cancellations;
- attribution-window maturity.

## Privacy Principles

- Use pseudonymous internal identifiers.
- Minimize collection to fields required for a defined measurement purpose.
- Store consent state with the event.
- Apply retention limits and role-based access.
- Never assume advertisers can access private AI conversations.
- Keep sensitive raw identity data out of analytical outputs.
- Publish only aggregate results when small cells could expose individuals.

## Serving Layer

Dashboards should expose at least three values side by side:

1. platform-attributed conversions;
2. deduplicated first-party conversions;
3. experiment-estimated incremental conversions.

Differences are a feature of the measurement system, not an error to hide.
