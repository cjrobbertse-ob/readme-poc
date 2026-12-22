---
title: 'Validate: VRP Payments with Delegated SCA'
excerpt: >-
  Validate separate authentication at setup and payment, rejected instructions
  and bank-reported outcomes.
hidden: true
---
Compare the simulated consent and individual payment with the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-with-delegated-sca/latest/) before marking the journey live.

- [Published consent setup wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/PISP-VRP-3.3-Delegated-SCA-account-selection-@ASPSP.png)
- [Published individual payment wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/VRP-Payments-with-delegated-SCA-1.png)

1. Verify that the provider and bank show the same GBP 30.00 per-payment cap, GBP 100.00 monthly cap, GBP 900.00 annual cap, and expiry date. Verify that the bank authenticates consent setup and that setup does not initiate a payment.
2. Select **Within limits** and use the sample payee. Verify that the authentication screen shows the amount and payee, including the sample account details. The customer must authenticate this payment even though it is within limits. After authentication, verify that the PISP shows the bank’s result and payment identifier without implying settlement.
3. Select **Authentication incomplete** and attempt authentication. Verify that no instruction is submitted. Repeat the eligible scenario and select **Leave without authenticating** to confirm the same result.
4. Run **Above per-payment limit** and **Consent revoked**. Verify that the bank rejects both authenticated instructions and the PISP displays the correct reason. Authentication does not override consent checks.

| Live implementation check | Written guidance |
| --- | --- |
| Consent parameters | Setup items 1 and 10. Verify that users can edit parameters and that multiple periodic limits are supported. The example uses fixed values. |
| Delegated authentication and funds check | Payment items 3 and 4. Verify dynamic linking to amount and payee and the ability to request and receive a funds response before submission. The simulator performs neither real authentication nor a funds check. |
| Direct-channel limits | Payment item 5a, checklist **28f**. Verify bank limits independently of consent limits. |
| Confirmation and refunds | Payment item 6, refs **25, 26**. Show the bank’s result; if refunds are offered, include the [Payment Refunds](/docs/payment-refunds) journey. |

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="vrp-payments-with-delegated-sca-wireframes" />