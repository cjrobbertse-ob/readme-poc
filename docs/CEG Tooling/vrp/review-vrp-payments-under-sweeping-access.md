---
title: 'Review: VRP Payments under Sweeping Access'
excerpt: Review setup, proration, payment outcomes and source mappings before release.
hidden: true
---
Check that the sweeping simulator separates consent setup from later initiation and applies the correct first-period cap.

1. Select **Reload from ReadMe**. Verify that the explorer loaded the Sweeping Access wireframes and guidance, then resolve any errors in **Checks**.
2. In **Traceability: roundels to CEG guidance**, check the setup markers and payment markers **101–104**, which follow written payment items 1–4. Check setup item 11 and payment item 3a in the guidance separately; the simulator does not attach them to controls.
3. Use the scenario matrix for both account selection routes and all four later payment scenarios. Only **Within prorated limit** should reach **Sweep initiated**. Check the sample terms link manually, then use the [validation guide](/docs/validate-vrp-payments-under-sweeping-access) to verify the amounts and messages.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="vrp-payments-under-sweeping-access-wireframes" />