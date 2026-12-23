---
title: 'Validate: Combined CBPII'
excerpt: >-
  Test consent, cancellation, response and restoration paths against the
  originals.
hidden: true
---
Check each combined CBPII outcome against its original journey before marking the combined simulator live.

1. Open the [combined simulator](/docs/interactive-combined-cbpii) and the relevant original validation guide: [Consent setup](/docs/validate-consent-for-confirmation-of-funds), [Yes / No response](/docs/validate-confirmation-of-funds-y-n-response), or [Re-authentication](/docs/validate-re-authentication-of-cof-access).
2. Run the paths below in both device views. Select **Restart** after changing an option.
3. For setup and re-authentication, run **Ongoing** and **Time-limited**. Check that the same masked account and duration appear at both the issuer and bank. Verify that **Proceed** and **Cancel** have equal prominence at the bank. Cancel there and then at the issuer in a separate run; issuer cancellation must not reach the bank.
4. For the response variant, run all three scenarios on both networks. Confirm that the sample card transaction comes first and the background request includes the existing consent ID, amount and currency, and issuer request reference.

| Variant and path | Expected result |
| --- | --- |
| Consent setup → Proceed | The issuer confirms that both permissions are in place. No funds check ran. |
| Consent setup → Cancel | The issuer shows **Funds checks not set up**. No check ran. |
| Re-authentication → Proceed | After bank authentication and a separate decision to proceed, the issuer confirms access for future checks only. |
| Re-authentication → Cancel | The issuer shows **Funds-check access not restored**. No check ran. |
| Yes / No response → Yes | The check completes with a response ID and confirms funds cover the amount. It does not reserve funds or confirm payment. |
| Yes / No response → No | The check completes with a response ID and reports insufficient funds. The notification recommendation is subject to the customer's negative-alert preference. |
| Yes / No response → Unable to respond | The result is unknown, not **No**. The example explains the timeout and does not show a yes/no response ID. |

Use the [review page](/docs/review-combined-cbpii) to inspect primary routes. The simulator does not test real authentication, token issuance, response timing or concurrent checks.

## Verify roundels

1. On desktop and mobile, run **Consent setup** and **Re-authentication**. Check **8–13** from issuer review through the return to the issuer, and **4** only on success. On re-authentication, check **14** and **15** at the start.
2. Run **Yes / No response** on both networks. Check **5** on the background request, **6** for a completed result and **7** when availability is unknown.
3. Open each roundel and follow **Source** to the [Combined CBPII reference](/docs/combined-cbpii#source-roundel-coverage). The original setup roundel 1 covers account entry or selection, which the combined example does not simulate.