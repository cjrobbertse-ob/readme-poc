---
title: 'Validate: VRP Payments with SCA Exemption'
excerpt: >-
  Validate setup SCA, consent limits, revocation and initiation notifications
  against the published CEG.
hidden: true
---
Compare the simulated consent and payment journeys with the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-with-an-sca-exemption/latest/) before marking them live.

- [Published consent setup wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/PISP-VRP-1.3-SCA-exemption-account-selection-@PISP.png)
- [Published later payment wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/1Z-6.1.1-Variable-Payments-with-SCA-exemption-2.png)

1. Try both account selection routes. Verify that the PISP and bank show the same fixed payee, GBP 30.00 per-payment limit, GBP 100.00 calendar-month limit, GBP 900.00 calendar-year limit, and ongoing duration. Verify that the bank gives the customer time to review and requires SCA before confirming consent.
2. Run **Eligible payment**. Verify that the bank applies an available exemption only at the later payment stage. The success notification must show the payment details and **Payment initiated**, without claiming execution or settlement.
3. Run **Above per-payment limit**, **Above cumulative limit**, and **Consent revoked**. Verify that each fails for the stated reason. The monthly case must fail even though GBP 25.00 is below the per-payment maximum, because the combined amount would be GBP 110.00.
4. Run **Bank requires SCA**. Verify that the unattended attempt reports no initiation and does not imply the bank’s requirement was skipped.

| Check | Written guidance |
| --- | --- |
| Consent setup and periodic limits | Setup items 1–15; items 10 and 11 are written-only. | 
| Funds checks | Payment item 1 uses **VRP payment** in the written guidance and **Sweeping payment** in the wireframe. Verify capability separately; the simulator makes no funds check. |
| Payment limits, exemption and notifications | Payment items 2–4 (simulator markers 102–104); checklist refs **28d**, **28c**, and **25, 26**, respectively. |
| Direct-channel limits | Payment item 3a, ref **28f**, is written-only. Verify the bank’s real direct-channel limits independently. |

When validating a live implementation, also check that the customer can set or edit consent parameters and that multiple periodic limits are enforced independently. The simulator uses fixed sample values and demonstrates a monthly breach; it does not test an annual breach or expiry.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="vrp-payments-with-an-sca-exemption-wireframes" />