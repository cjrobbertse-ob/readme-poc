---
title: 'Validate: Combined VRP'
excerpt: Check every combined VRP scenario against the corresponding original journey.
hidden: true
---
Check that each scenario in the combined VRP simulator reaches the same outcome as its original journey.

1. Open the [combined simulator](/docs/interactive-vrp-payments) and the matching original in separate tabs: [SCA exemption](/docs/validate-vrp-payments-with-an-sca-exemption), [Sweeping access](/docs/validate-vrp-payments-under-sweeping-access), or [Delegated SCA](/docs/validate-vrp-payments-with-delegated-sca).
2. Try both account-selection routes for SCA exemption and sweeping access. For delegated SCA, confirm that only **At bank** is available. For every route, check that the bank authenticates consent and that setup initiates no payment.
3. For **SCA exemption**, check that **Review at bank** shows one debit account, a GBP 200.00 per-payment limit, a GBP 1,000.00 monthly limit and an expiry date of 24 September 2028.
4. Run each scenario below. Select **Restart** after changing options and repeat in both device views.

| Variant | Scenario | Expected result |
| --- | --- | --- |
| SCA exemption | Eligible payment | The bank applies an available exemption and accepts initiation of GBP 25.00. |
| SCA exemption | Above per-payment limit | The bank rejects GBP 210.00 against a GBP 200.00 limit. |
| SCA exemption | Above cumulative limit | GBP 985.00 already paid plus GBP 25.00 would total GBP 1,010.00. The bank rejects the payment because the total exceeds the GBP 1,000.00 monthly limit. |
| SCA exemption | Consent revoked | The bank rejects the payment because consent was revoked. |
| SCA exemption | Bank requires SCA | The unattended attempt does not initiate. |
| Sweeping access | Within prorated limit | GBP 5.00 already swept plus GBP 8.00 totals GBP 13.00 against the GBP 17.00 October cap. The bank accepts initiation. |
| Sweeping access | Above prorated limit | GBP 5.00 already swept plus GBP 14.00 totals GBP 19.00. The bank rejects it even though GBP 14.00 is below the per-payment cap. |
| Sweeping access | Consent revoked | The bank rejects the sweep because consent was revoked. |
| Sweeping access | Bank requires SCA | The unattended sweep does not initiate. |
| Delegated SCA | Within limits | After separate authentication of the amount and payee, the bank accepts initiation of GBP 24.00. |
| Delegated SCA | Authentication incomplete | The provider submits nothing. Verify the same result with **Leave without authenticating**. |
| Delegated SCA | Above per-payment limit | The bank rejects the authenticated GBP 40.00 instruction. |
| Delegated SCA | Consent revoked | The bank rejects the authenticated instruction because consent was revoked. |

For each success, confirm that the notification reports **initiation**, not execution or settlement. The simulator does not perform a real funds check, test real bank limits or validate real authentication. Use the [review page](/docs/review-vrp-payments) to inspect the route matrix and guidance links.

## Verify roundels

1. Run each variant on desktop and mobile. Check **11–14** during consent review and redirect, **15** when choosing the account at the bank, **16** before setup authentication and **18** on return.
2. On **Sweeping access**, check **17** and **22** on bank review. On **Delegated SCA**, check **20** at payee selection and **21** and **9** on payment verification. Check **19** for Confirmation of Funds in all three variants.
3. Open each roundel and follow **Source** to the [Combined VRP reference](/docs/vrp-payments#source-roundel-coverage). Use its coverage table to compare the local number with the source item.