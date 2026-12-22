---
title: 'Validate: Bulk / Batch Payments'
excerpt: >-
  Validate complete and incomplete bulk and batch payment paths against the
  published wireframe and checklist.
hidden: true
---
Compare the sample bulk and batch journeys with the [published Open Banking guidelines](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/bulk-batch-payments/latest/) before marking them live.

![Published bulk and batch payments wireframe with numbered markers](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.7.-Bulk-Batch-Payments.png)

1. Select **Complete bulk**. At consent, check the total, count, file reference, masked debit account, shared scheme and shared requested date. Verify that neither provider asks the customer to reselect values present in the file.
2. Select **Bulk missing debit account**. Verify that consent names the bank and the account picker opens only after authentication. Verify that the selected account funds both payments on the bank review screen.
3. Select **Complete batch**. Verify that the bank review shows two debit accounts and preserves each payment’s requested date without asking for a shared date.
4. Select **Batch missing shared scheme and date**. After authentication, use the sample shared details. Verify that both payments use those values, retain their original debit accounts and never open an account picker.
5. At the bank review, verify that **Proceed** and **Cancel** have equal prominence. Select **Proceed** and check that the PISP shows acceptance for processing, not settlement. Repeat and select **Cancel**. Verify that the PISP shows **Payment instructions not submitted**.

| Stage | Written items and checklist references | Expected result |
| --- | --- | --- |
| Payment file | 1 → 21; 2 → 23, 24; 3 → 22 | The PISP uses account, scheme and date details when the file supplies them. |
| Consent and redirect | 4 → 8; 5–6 → CX considerations | Consent shows the applicable instructions and explains the handoff. |
| Authenticate and review | 7 → 19, 1; 8 → 20; 9–11 → review guidance | Missing details are collected only where eligible, and both review actions are equally prominent. |
| Return and status | 12 → return guidance; 13 → 25, 26; 14 → 27 | Acceptance and execution status are distinct from settlement. |

Check written item **8a** (checklist **28f**) separately. The simulator does not test whether bank payment limits match those in the direct online channel.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="bulk-batch-payments-wireframes" />