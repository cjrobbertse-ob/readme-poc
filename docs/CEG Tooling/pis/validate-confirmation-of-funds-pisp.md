---
title: 'Validate: Confirmation of Funds for PISPs'
excerpt: >-
  Validate direct and data-based funds checks, repeat-check rules and initiation
  messages against the published flow.
hidden: true
---
Validate the simulated funds check against the **Process Flow** in the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/confirmation-of-funds-pisp/latest/).

1. Select **Yes then submit**. Choose the sample payer account and confirm that the check is available only after bank authentication. Verify that **Yes** means funds were available at the time of the check. The final screen should report acceptance for processing separately, without claiming execution or settlement.
2. Run **No then stop** and **No then submit**. Both must show insufficient funds. The stop path must show **Not submitted**. The submit path must show that the instruction was submitted but rejected in this example, without implying that all payments with a **No** are rejected.
3. Run **Bank provides data**. Verify that the PISP determines availability from the data rather than presenting the result as a direct **Yes** from the bank.
4. Run **No then recheck permitted**. Verify that a second check is available only in the scenario where both bank permission and valid authorisation are present. Run **No then recheck unavailable** and verify that no second request is offered after expiry. When validating a live implementation, also verify that no second request is made if the bank disallows it even while authorisation is valid.

| Stage | Items and checklist references | Expected result |
| --- | --- | --- |
| Stage and authenticate | 1 → 22; 2 → redirect guidance; 3 → 19, 1 | The PISP stages the payment and the bank authenticates the customer. |
| Return and check | 4 → return guidance; 5 → request timing; 6–7 → 29a, 29b | The PISP checks after authentication and distinguishes a direct response from its own determination. |
| Show initiation status | 8 → Yes handling; 9 → No handling and repeat checks | The funds result and initiation result are separate, and a repeat check depends on both required conditions. |

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="confirmation-of-funds-pisp-wireframes" />