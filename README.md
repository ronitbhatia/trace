# Trace

**[Open the live demo →](https://ronitbhatia.github.io/trace/)** · [Engineering notes](docs/engineering.md) · [Test checklist](docs/testing.md)

Two accounts receive **£48,750** each. Both send **£46,200** overseas just 42 minutes after the last deposit. Why would an investigator escalate one case and send the other for routine review?

Trace is an interactive anti-money laundering (AML) investigation prototype. It puts the money trail, customer records and supporting evidence on one screen so an analyst can check a draft finding before deciding what to do next.

[![Trace showing five incoming payments, a £46,200 overseas transfer and a draft recommendation for enhanced review](docs/investigation.png)](https://ronitbhatia.github.io/trace/)

## Try it in under a minute

Select **Play walkthrough** in the [demo](https://ronitbhatia.github.io/trace/) to watch both cases and open the impact calculator. On mobile, select **Play**.

To investigate at your own pace, start with **Personal account**.

1. Select a sender on the flow diagram to inspect a payment. Choose **Run investigation**.
2. Open citation **3** to check the counterparties, then **4** to read the fictional bank policy.
3. Switch to **Business account** and run the investigation again. Compare the supporting records.
4. Select **Review findings**. Accept the draft, request information or escalate. Enter a reason and check the **Activity log**.

| Evidence | Personal account | Business account |
| --- | --- | --- |
| Account holder | James Mitchell, software consultant | Alder Imports, wholesale importer |
| Monthly baseline | £4,200 declared income | £52,500 typical sales |
| Incoming payments | Five new senders, no documents | Five established customers, matching invoices |
| Overseas beneficiary | Unverified | Verified supplier |
| Suggested next step | Enhanced review | Routine analyst review |

Both cases move **94.8%** of incoming funds overseas. The supporting documents and beneficiary verification change the suggested route. The reviewer can choose a different outcome in either case.

## Explore the business case

Open **Impact** and adjust the alert volume, preparation times and hourly cost. At 10,000 alerts per month, reducing preparation from 30 to 10 minutes would free about **3,333 analyst hours per month**. At £35 per hour, that represents **£1.4 million in annual capacity**.

These figures illustrate a scenario in which every alert receives assistance. Actual time savings, review quality and operating costs would need to be measured in a pilot.

## Run locally

Download [index.html](https://raw.githubusercontent.com/ronitbhatia/trace/main/index.html) and open the saved file in a modern browser. The single file includes the CSS, JavaScript, SVG diagram and synthetic records. It works offline without installation, credentials or a server.

## Prototype boundaries

- **Computed in the browser** — transaction totals, ratios, a policy rule, reviewer activity and capacity estimates.
- **Simulated** — the AI workflow uses timed steps and text templates. The evidence links open fictional records embedded in the page. No model or banking system is connected.
- **Session only** — refreshing clears both cases and their review notes. No action closes an alert or submits a report. Use fictional information only.

Built by [Ronit Bhatia](https://github.com/ronitbhatia) as an independent prototype. All customers, transactions and policies are fictional.
