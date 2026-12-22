---
title: 'Validate: Standing Orders'
excerpt: >-
  Validate fixed-term and ongoing standing orders against the published
  wireframe and checklist.
hidden: true
---
Compare the standing-order simulation with the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/standing-orders/latest/) before marking it live.

![Published standing-order wireframe with numbered markers for setup, consent, bank authentication and confirmation](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.4-FDP-Supp-Info.png)

1. Select **Fixed term** and **Dates unchanged**. Choose the sample funding account. Verify that setup, consent, bank review and confirmation show a first payment of GBP 25.00, monthly payments of GBP 30.00 after that, and a total of three payments.
2. Restart with **Ongoing** and verify that **No end date** replaces the payment count throughout. Repeat with **Different execution date** for each term. At the bank, verify that 15 October 2027 is the scheduled date and 18 October 2027 is the date the bank will use. Only that payment moves; the monthly schedule stays the same.
3. Select **Proceed** and verify that the PISP shows the revised October date and confirms setup without saying that any payment has executed or settled. Verify that the PISP directs the customer to the bank to amend or cancel the order.
4. Repeat the different-date path and select **Cancel**. Verify that the PISP shows **Standing order not set up**. This aborts setup; it does not cancel an existing order.

| Stage | Written items and checklist references | Expected result |
| --- | --- | --- |
| Set up standing order | 1 → 22; 2 → 21; 3 → 24 | The PISP shows the payee, schedule and funding account. |
| Consent and redirect | 4 → 8; 5 and 6 → CX considerations | The consent screen shows the schedule and explains the handoff to the bank. |
| Authenticate and review | 7 → 19, 1; 8 → 20, 28; 9 → CX consideration | The bank shows the schedule, identifies the affected payment and explains what Proceed commits the customer to. |
| Return and show status | 10 → return guidance; 11 → 25, 26; 12 → amendment and cancellation guidance; 13 → 27 | The PISP shows setup and the latest available execution status as separate concepts. |

Check written item **8a** (checklist **28f**) separately: the bank must match the limits in its direct online channels. The simulator does not test real payment limits.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="standing-orders-wireframes" />