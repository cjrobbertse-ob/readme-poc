---
title: 'Review: Payment Refunds'
excerpt: >-
  Review checkout permission choices, refunds guidance markers and
  original-payment confirmation.
hidden: true
---
Check that the Payment Refunds simulation keeps consent to pay separate from permission to request refund details.

1. Select **Reload from ReadMe**. Verify that the explorer loaded the Payment Refunds wireframes and guidance, then resolve any errors in **Checks**.
2. In **Traceability: roundels to CEG guidance**, check items 1–5. Items 1 and 3 both map to checklist ref **8a** as printed on the published Payment Refunds page.
3. Use the scenario matrix to verify that **Refund possible** reaches the confirmation with refund details and **Refund not realistically possible** reaches the confirmation without them. The matrix follows the first primary button, so manually test **Agree to pay without allowing the refund-details request** on the **Refund possible** path.
4. Use the [validation guide](/docs/validate-payment-refunds) to check the messages and the separate requirements for issuing a later refund.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="payment-refunds-wireframes" />