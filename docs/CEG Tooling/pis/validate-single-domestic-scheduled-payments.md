---
title: 'Validate: Scheduled Payments – Future Dated'
excerpt: >-
  Validate the future-dated payment simulator against the published wireframe
  and written guidance.
hidden: true
---
Compare the scheduled-payment simulator with the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-scheduled-payments/latest/) before marking it live.

![Published scheduled-payment wireframe with numbered markers and standing-order fields](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.4-FDP-Supp-Info.png)

The published image includes standing-order fields and places markers 2 and 3 beside the date and account controls, respectively. Use the **written** guidance for the mapping below. The simulator schedules one payment, not a recurring series.

1. Select **Requested date available**, choose the sample account, and verify that the date shown at consent is the date shown on **Payment scheduled**. The bank should not add a separate confirmation screen on this path.
2. Restart and select **Bank proposes a different date**. At the bank, verify that the screen shows both dates and explains the difference. Select **Proceed** and verify that the PISP shows the adjusted date and **Scheduled, not executed**.
3. Repeat the changed-date path and select **Cancel**. Verify that no payment was scheduled. This is cancellation before scheduling, not cancellation of an existing scheduled payment.
4. On **Payment scheduled**, verify that instructions for changing or cancelling the payment direct the customer to the bank’s own channel, where supported.

| Stage | Written items and checklist references | Expected result |
| --- | --- | --- |
| Set up payment | 1 → 22; 2 → 24; 3 → 21 | The PISP shows one payment, the payer account, and the expected date. |
| Consent and redirect | 4 → 8; 5 and 6 → CX considerations | The customer gives consent at the PISP with the expected date visible and knows they are going to the bank. |
| Authenticate and review | 7 → 19, 1; 8 → 20, 28; 9 → CX consideration | The bank explains a changed date and makes clear what Proceed does. |
| Return and show status | 10 → return guidance; 11 → 25, 26; 12 → change or cancellation guidance; 13 → 27 | The PISP shows the scheduled date and status without implying execution or settlement. |

Check written item **8a** (checklist **28f**) on the [guidance page](/docs/single-domestic-scheduled-payments). It has no marker in the published image.

<CEGJourneyExplorer catalogue="ceg-journeys-catalogue" journey="single-domestic-scheduled-payments-wireframes" />