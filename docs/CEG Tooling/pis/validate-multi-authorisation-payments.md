---
title: 'Validate: Multi-authorisation Payments'
excerpt: >-
  Validate account selection, supplementary bank review, cancellation and
  approval status against the published guidance.
hidden: true
---
Compare the simulated multi-authorisation payment with the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/multi-authorisation-payments/latest/) before marking it live.

![Published multi-authorisation payment wireframe with numbered markers](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.8.-Multi-Authorisation-Payments-2.png)

1. Select **Account selected at PISP** and choose the sample debit account. At the bank, verify that the review screen shows the payment details, sample signatories, requirement for further approval, and **Proceed** and **Cancel** on the same screen.
2. Select **Account selected at bank**. Verify that consent identifies the bank without claiming the customer already chose an account. After authentication, choose the account and verify that it appears on the bank review screen.
3. Select **Complete order without supplementary information**. Verify that authentication returns the customer to the PISP without a separate bank review screen.
4. On a submitted path, verify that the confirmation shows **1 of 2** approvals, the status timestamp, and the deadline. Select **View sample status update**. Verify that **2 of 2** approvals and the later timestamp appear without saying the payment executed or settled. For implementations, check separately that fields the bank does not supply are not invented.
5. Repeat a bank review path and select **Cancel**. Verify that the PISP shows **Payment not submitted** without any approval confirmation. On a successful PISP account selection path, also verify that saving details requires explicit agreement and that declining leaves the payment status unchanged.

| Stage | Written items and checklist references | Expected result |
| --- | --- | --- |
| Set up and consent | 1 → 22; 2 → 24; 3 → 8; 4–5 → CX considerations | The customer confirms the payment details and understands the handoff to the bank. |
| Authenticate and review | 6 → 19, 1; 7–11 → bank review guidance | The bank shows the applicable supplementary information and lets the customer proceed or cancel on that screen. |
| Return and confirm | 12 → return guidance; 13 → 25, 26; 14 → optional saving; 15 → 27 | The PISP displays bank-supplied approval progress and keeps it separate from execution status. |

Check written item **6a** (checklist **28f**) separately: the simulator does not test direct-channel payment limits.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="multi-authorisation-payments-wireframes" />