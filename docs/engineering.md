# How Trace works

[Overview](../README.md) · [Source](../index.html) · [Verification](testing.md)

Trace keeps the entire demo in one HTML file so a reviewer can open a downloaded copy without a build step or a network connection. The two scenarios share payment amounts and timestamps. Changing the customer context makes the effect of the evidence easy to inspect.

## Follow a case through the source

| Area in `index.html` | Responsibility |
| --- | --- |
| `cases`, `records`, `amounts`, `times` | Define the two profiles, invoice references, verification flags and shared payment sequence. |
| `graph()`, `ledger()` | Draw the SVG flows and display transactions, evidence and activity. |
| `start()`, `stop()`, `nextTour()` | Advance the timed demonstration, cancel work and move between cases. |
| `evaluateCase()` | Return the proposed review route and templated findings. |
| `side()`, `evidence()` | Display the draft and open supporting records. |
| `review()` | Require a reason and record the selected disposition in memory. |
| `impact()`, `calc()` | Read slider values and update capacity estimates. |

## Decision logic

The first five transfers are receipts. The sixth is the overseas payment. The code sums the receipts, divides the outgoing amount by that total and rounds the displayed percentage to one decimal place. The rule uses the unrounded ratio.

```js
const documented = amounts.every((_, i) => Boolean(record.invoices[i]))
const rapid = sent / total >= 0.9
const enhanced = rapid && (!documented || !record.verified)
```

A missing invoice reference on any of the six transfers or an unverified beneficiary triggers enhanced review when the ratio reaches 90%. Otherwise the suggested route is routine review. The income multiple adds context to the draft and has no effect on routing.

The 72-hour window is built into the sample data. The code does not parse timestamps, authenticate invoices or verify identities. The threshold belongs to the fictional policy. The fixed narrative assumes either all invoices are present or all are missing. If adding partially documented cases, update the narrative and test it against each payment.

## Evidence and state

The four citations point to the customer profile, outgoing transfer, counterparty records and policy v2.1. They are fixed links into local data. The animated checks do not query external services.

Each case has its own stage, activity log and review decision. Switching cases cancels an unfinished run and preserves completed work. Reloading the page or restarting the walkthrough clears both cases. The activity log is temporary and unsuitable as an audit record.

## Capacity model

```text
Monthly hours saved = alerts × (manual minutes − assisted minutes) / 60
Annual capacity value = monthly hours saved × hourly cost × 12
Preparation time reduction = (manual minutes − assisted minutes) / manual minutes
```

The calculator rounds only for display. The model assumes full adoption and excludes implementation and operating costs. To validate it, compare manual and assisted preparation on matched cases, measure reviewer corrections and check how often high-risk cases are missed.

## Deployment and changes

GitHub Pages serves the root of `main`. Keep the entry point named `index.html`. Run the [test checklist](testing.md) locally before publishing and repeat the walkthrough on the [live site](https://ronitbhatia.github.io/trace/) after deployment. Refresh [the README screenshot](investigation.png) when the interface changes.

For a real pilot, replace fixtures with authorised, read-only records. Enforce access limits on the server, track policy versions, validate each claim against its sources and preserve reviewer decisions in a durable audit log. Keep manual review available when evidence is incomplete or a service fails.
