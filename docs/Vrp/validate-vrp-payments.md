---
title: 'Validate: Variable Recurring Payments'
excerpt: >-
  Test 13 scenario paths and the applicable account routes for all three VRP
  variants.
---
Validate each VRP variant from consent setup through the later payment before marking it **Live**.

1. Test both **Mobile app** and **Desktop browser**. Repeat every exemption and sweeping scenario with account selection at the PISP and at the bank. Delegated SCA offers only bank-side selection in this simulator. Change variants, verify only applicable options remain, then select **Restart**.
2. Check that the PISP and bank show the same limits, duration and applicable payee or destination. Confirm that consent setup requires bank SCA and does not initiate payment. Open the sample terms and return to consent.
3. Run each scenario below. Confirm successful initiation shows payment details and an identifier without implying execution or settlement. For delegated SCA, manually test **Leave without authenticating** as well as the incomplete authentication scenario.

| Variant | Scenario | Expected result |
| --- | --- | --- |
| SCA exemption | Eligible payment | Bank applies an available exemption and accepts GBP 25.00 for initiation. |
| SCA exemption | Above per-payment limit | Bank rejects GBP 40.00 against the GBP 30.00 cap. |
| SCA exemption | Above cumulative limit | GBP 85.00 + GBP 25.00 brings the monthly total to GBP 110.00, above GBP 100.00. |
| SCA exemption | Consent revoked | Bank rejects the later attempt. |
| SCA exemption | Bank requires SCA | The unattended attempt does not initiate. |
| Sweeping access | Within prorated limit | GBP 5.00 + GBP 8.00 is GBP 13.00, within the GBP 17.00 October cap. |
| Sweeping access | Above prorated limit | GBP 5.00 + GBP 14.00 is GBP 19.00, above the prorated cap even though the payment is below GBP 15.00. |
| Sweeping access | Consent revoked | Bank rejects the sweep. |
| Sweeping access | Bank requires SCA | The unattended sweep does not initiate. |
| Delegated SCA | Within limits | GBP 24.00 initiates only after in-session authentication for this amount and payee. |
| Delegated SCA | Authentication incomplete | No instruction is submitted. |
| Delegated SCA | Above per-payment limit | Bank rejects the authenticated GBP 40.00 instruction against the GBP 30.00 cap. |
| Delegated SCA | Consent revoked | Bank rejects the authenticated instruction under revoked consent. |

## Live implementation checks

- Confirm editable consent terms, independent enforcement of each periodic cap, and expiry. For sweeping, verify the PISP’s attestation and the October calculation: 17 of 31 days, with the per-payment and consent-aligned annual caps unchanged.
- Verify the ability to request and receive a pre-payment funds check. A positive answer does not override consent and is not a payment result.
- Check the bank’s direct-channel limits (28f), the applicable exemption or Transfer to Self, and dynamic linking for delegated SCA.
- Verify notifications distinguish setup from payment initiation, rejection and settlement. If refunds are offered for delegated SCA, include the [Payment Refunds](doc:payment-refunds) journey.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="vrp-payments-wireframes" />