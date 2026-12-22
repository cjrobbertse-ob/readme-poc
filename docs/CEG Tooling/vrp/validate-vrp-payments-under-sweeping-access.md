---
title: 'Validate: VRP Payments under Sweeping Access'
excerpt: >-
  Validate authenticated setup, first-period proration, rejection and initiation
  notifications.
hidden: true
---
Compare the simulated consent and sweep with the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-under-sweeping-access/latest/) before marking the journey live.

- [Published consent setup wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-6.1.5-Sweeping-Consent-setup-account-selection-@PISP-1.png)
- [Published sweeping payment wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/1Z-6.1.5-Sweeping-Variable-Payments-with-SCA-exemption-2.png)

1. Try both account selection routes. Verify that the bank asks for an account only when it has not already been selected. Check that the provider and bank show the same destination, GBP 15.00 per-payment cap, consent duration and periodic limits. Verify that setup requires SCA and that confirming consent does not initiate a payment.
2. Check October proration: 17 eligible days of 31, including 15 October, reduce the GBP 31.00 cap to GBP 17.00. The per-payment cap remains GBP 15.00 and the consent-aligned annual cap remains GBP 100.00.
3. Run **Within prorated limit**. The previous GBP 5.00 plus GBP 8.00 totals GBP 13.00. Verify that the confirmation shows successful initiation and payment details without implying settlement.
4. Run **Above prorated limit**. GBP 14.00 is below the per-payment cap, but the total of GBP 19.00 exceeds the October cap. Verify that the bank rejects initiation for that reason. Run **Consent revoked** and verify a separate rejection message.
5. Run **Bank requires SCA**. Verify that the unattended attempt does not initiate and does not claim the bank’s authentication requirement was satisfied.

| Live implementation check | Written guidance |
| --- | --- |
| Editable terms, sweeping attestation and multiple limits | Verify the customer can edit the consent terms, that the PISP attests that the activity qualifies, and that the bank enforces multiple periodic limits independently. The simulator uses fixed values. |
| Confirmation of Funds | Payment item 1 requires the ability to request and receive a pre-payment response. The simulator does not make a request; validate this separately. |
| Consent boundaries, exemptions and notifications | Payment items 2–4 map to **28d**, **28c**, and **25, 26**. The eligible simulation illustrates Trusted Beneficiary, not the eligible same-bank Transfer to Self option. |
| Direct-channel limits | Payment item 3a maps to **28f**. Validate the bank’s real minimum and maximum independently. |

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="vrp-payments-under-sweeping-access-wireframes" />