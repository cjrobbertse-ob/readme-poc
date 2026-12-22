---
title: 'Validate: Account Selection at ASPSP'
excerpt: >-
  Compare the bank-side account selection simulation with the published
  wireframe.
hidden: true
---
Compare the ASPSP account-selection simulation with the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-aspsp/latest/) before marking it live.

![Published Account Selection at ASPSP wireframe showing roundels 1–13](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.3.-Single-Domestic-Payments-Acc-Selection-ASPSP-2.png)

1. Select **Payment initiated**. Choose a bank at the PISP and verify that the consent screen shows the bank but does not ask you to choose a payer account.
2. Authenticate at the bank. Try **Proceed** without selecting the sample account: the simulator should ask you to select an account. Select the account, verify that **Proceed** submits the payment without another consent request, and continue to the PISP’s **Payment initiated** screen.
3. Repeat and select **Cancel** on the bank’s account-selection screen. Then restart and try **Authentication fails**. Both runs should return to the PISP without initiating a payment.

| Stage | Roundels and checklist references | Expected result |
| --- | --- | --- |
| Choose provider and give consent | 1 → 22; 2 → 24; 3 → 8; 4 and 5 → CX considerations | The PISP collects consent and sends the customer to the bank they selected. |
| Authenticate | 6 → 19, 1; 7 → CX consideration | The customer authenticates before selecting the payer account. They do not submit the payment on this screen. |
| Select account and submit | 8 and 10 → CX considerations; 9 → 23 | The bank shows the payment details and account selector on the same screen. **Proceed** submits the payment; **Cancel** does not. |
| Return and show status | 11 → CX consideration; 12 → 25, 26; 13 → 27 | The PISP shows the payment ID and distinguishes initiation from settlement. The simulator does not fetch later updates. |

Open the roundels to compare their guidance and checklist references with the source. Check item **9a** (checklist **28f**) on the [guidance page](/docs/single-domestic-payments-acc-selection-aspsp); it has no roundel in the source image.

<CEGJourneyExplorer catalogue="ceg-journeys-catalogue" journey="single-domestic-payments-acc-selection-aspsp-wireframes" />