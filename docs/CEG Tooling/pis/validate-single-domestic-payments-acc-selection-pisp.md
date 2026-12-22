---
title: 'Validate: Account Selection at PISP'
excerpt: >-
  Compare the simulated payment journey with the official wireframe and validate
  its guidance markers.
hidden: true
---
Compare the Account Selection at PISP simulation with the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/) before marking the journey live.

![Published Account Selection at PISP wireframe showing numbered roundels 1–12](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.1.-Single-Domestic-Payments-Acc-Selection-PISP-3.png)

1. Select **Payment initiated**, then select **Use saved account ending 1234**. Verify that the PISP consent screen shows that account and that the bank does not ask for separate payment confirmation. Open roundels 1–12 on this path and compare them with the published source. The tool uses illustrative screens for the redirect arrows.
2. Restart and select **Enter payer account details**, then **Use sample account ending 5678**. Verify that the PISP consent screen shows the sample account. Do not enter real account details.
3. Restart and select **Choose the account at my bank**. Verify that the PISP consent screen names the bank but not a payer account. At the bank, select the sample account ending in 9012 before continuing to authentication.
4. At the successful outcome, try **Simulate saving payer account details** and **Continue without saving** on separate runs. Each should show a distinct result; neither stores data.
5. Restart, choose **Authentication fails**, and verify that the customer returns to the PISP without a payment being initiated. Repeat for each account-selection method.

| Stage | Published roundels | Expected result |
| --- | --- | --- |
| Choose payer account | 1 → 22; 2 → 24 | The PISP shows the payment details and lets the customer identify the payer account. |
| Consent and redirect | 3 → 8; 4 and 5 → CX considerations | The customer gives consent at the PISP and knows they are going to their bank to authenticate. |
| Authenticate | 6 → 28; 7 → CX consideration; 8 → 19, 1 | The bank shows the amount, currency and payee, and requires authentication without additional payment confirmation. |
| Return to PISP | 9 → CX consideration | The bank returns the customer to the PISP. The simulator’s Continue button represents the automatic handoff; it does not confirm the payment. |
| Show payment status | 10 → 25, 26; 11 → CX consideration; 12 → 27 | The PISP shows the reported status without implying settlement, and presents saving account details as optional. Later execution updates are described in the guidance, not fetched by the simulator. |

Check published item **6a** (checklist **28f**) on the [guidance page](/docs/single-domestic-payments-acc-selection-pisp). It covers payment limits and has no roundel in the source image.

<CEGJourneyExplorer catalogue="ceg-journeys-catalogue" journey="single-domestic-payments-acc-selection-pisp-wireframes" />