# Manual test checklist

[Overview](../README.md) · [Engineering notes](engineering.md) · [Live demo](https://ronitbhatia.github.io/trace/)

Open a fresh copy of `index.html` in a browser. Use fictional review notes. Record the browser, viewport and commit when reporting a failure.

## Investigation

| Action | Expected result |
| --- | --- |
| Open the personal case and compare the diagram with the ledger. | Five receipts sum to £48,750. One £46,200 transfer leaves £2,550. The percentage reads 94.8%. |
| Select a sender, the account holder and the overseas recipient. | Each opens the corresponding transaction or profile. Escape dismisses the dialog. |
| Run an investigation, cancel during a step and wait five seconds. | The run button returns. The cancelled run produces no draft. |
| Run again and inspect citations 1 through 4. | The profile, transfer, counterparty records and policy open in order. The draft suggests enhanced review. |
| Switch to the business account and run again. | The totals stay the same. Evidence shows invoice references and a verified supplier. The draft suggests routine review. |
| Switch back to the personal account. | Its original findings remain available. No business records appear. |

## Reviewer controls

1. Open **Review findings**. Try an empty reason and then spaces only. Neither should record a decision.
2. Choose **Escalate**, enter a fictional reason and select **Record review**. Check that the activity log contains the decision and reason.
3. Switch to the business case and **Accept draft**. Verify that the two logs remain separate.
4. Refresh, run a case and choose **Request information**. Enter `Check <b>invoice</b>`. The log should display the tags as literal text.
5. Refresh again. Both reviews should be cleared.

## Walkthrough and impact

- Start **Play walkthrough** from a fresh page. Both scenarios should run in sequence and finish on **Impact**.
- Confirm the defaults show 3,333 monthly hours, £1,400,000 annual capacity and 67% reduction. Change monthly alerts to 100. Annual capacity should become £14,000.
- Set the assisted and manual times equal. All three outputs should be zero.
- Return to the investigation, restart the tour and stop it. Wait five seconds and confirm the page no longer advances automatically.

## Layout and offline use

Check widths of 320, 390, 540, 768, 820, 1024 and 1440 CSS pixels. The page should fit the viewport. A wide transaction table can scroll inside its panel. Use Tab and Enter to open a diagram node and Escape to close it.

Disconnect from the network and open the downloaded HTML file. Repeat the walkthrough and check the browser console for errors. The file should need no remote scripts, styles, fonts or API calls.
