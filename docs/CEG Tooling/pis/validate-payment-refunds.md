---
title: 'Validate: Payment Refunds'
excerpt: >-
  Validate checkout permission, routing-detail confirmation and later refund
  reconciliation against the published guidance.
hidden: true
---
Compare the checkout simulation with the [published Payment Refunds guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/payment-refunds/latest/) before marking the journey live.

![Published Payment Refunds wireframe showing consent, return of account details, and confirmation](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/3Z-4.1.12-Payment-Refunds.png)

1. Select **Refund possible**. Verify that checkout names the details requested and explains how the payment provider may use or share them if the customer later requests a refund. Grant permission, authenticate, and choose the sample debit account. Verify that the provider confirms receipt of routing details for that account and states that no refund was issued.
2. Repeat **Refund possible** and decline permission while agreeing to pay. Verify that the original payment flow continues and that the refund-details confirmation does not appear.
3. Select **Refund not realistically possible**. Verify that checkout offers payment consent without asking for refund details and that the confirmation does not claim the provider received any.

| Stage | Published items | Expected result |
| --- | --- | --- |
| Checkout | 1 → 8a; 2 → language and purpose | The customer can distinguish payment consent from permission to request refund details. |
| Bank response | 3 → 8a as printed | With permission, the payment initiation response returns details of the account actually debited. Without permission, this journey does not request those details for refunds. |
| Confirmation | 4–5 → receipt and purpose disclosures | The provider confirms receipt only when it received details, states their purpose, and does not imply a refund was issued. |

## Optional: Validate later refund fulfilment

The simulator ends at checkout confirmation. Test the later refund flow separately if your implementation issues refunds:

1. Verify that the refund is a new payment sent to the original debit account, not a reversal.
2. Verify that the original reference is preserved. For example, `REF ORDER-1042` fits within 18 characters. If the original reference already occupies all 18 characters, use it unchanged rather than truncating it to fit a prefix.
3. For a GBP 48.00 original payment, reconcile two sample partial refunds of GBP 15.00 and GBP 10.00 as GBP 25.00 refunded against the original payment. The merchant is responsible for that reconciliation.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="payment-refunds-wireframes" />