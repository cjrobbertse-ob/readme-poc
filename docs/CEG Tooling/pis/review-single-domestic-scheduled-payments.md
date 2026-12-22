---
title: 'Review: Scheduled Payments – Future Dated'
excerpt: Check scheduled-payment routes, roundels, dates and outcomes before release.
hidden: true
---
Check that the Scheduled Payments simulation shows the right dates and outcomes before marking it live.

1. Select **Reload from ReadMe**. Verify that the explorer loaded the scheduled-payment wireframes and guidance, then resolve any errors in **Checks**.
2. Verify that **Traceability: roundels to CEG guidance** lists items 1–13. The simulator follows the written guidance for items 2 and 3: account selection and expected execution date. Item 8a has no roundel.
3. Use the scenario matrix to check that both date scenarios reach **Payment scheduled**. Then test **Cancel** manually from the changed-date screen: the matrix follows the first primary button and does not cover cancellation. Use the [validation guide](/docs/validate-single-domestic-scheduled-payments) to confirm what customers see.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="single-domestic-scheduled-payments-wireframes" />