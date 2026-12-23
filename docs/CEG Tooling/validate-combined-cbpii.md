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
3. For **Consent setup**, select **Use this sample account** before reviewing issuer consent. Confirm that the masked account appears at the issuer and bank and that issuer agreement does not grant bank permission. Cancel at account identification and again at issuer review in separate runs; neither should reach the bank.
4. For **Re-authentication**, confirm that the issuer explains why access ended and shows the original masked account without asking you to select a new one. In both consent variants, test **Ongoing** and **Time-limited** and check that the duration matches at the issuer and bank. Confirm that **Proceed** and **Cancel** have equal visual prominence at the bank, and test both outcomes.
5. For **Yes / No response**, run all three scenarios on both networks. Confirm that the card transaction comes first and the request includes the existing consent ID, amount and currency, and issuer request reference. Check that the request and response screens describe the background exchange and do not present simulator controls as customer actions.

| Variant and path | Expected result |
| --- | --- |
| Consent setup → Proceed | The issuer confirms that both permissions are in place. No funds check ran. |
| Consent setup → Cancel | The issuer shows **Funds checks not set up**. No check ran. |
| Re-authentication → Proceed | After bank authentication and a separate decision to proceed, the issuer confirms access for future checks only. |
| Re-authentication → Cancel | The issuer shows **Funds-check access not restored**. No check ran. |
| Yes / No response → Yes | The check completes with a response ID and confirms funds cover the amount. It does not reserve funds or confirm payment. |
| Yes / No response → No | The check completes with a response ID and reports insufficient funds. The example bank notification is separate from the response, and the recommendation respects the customer's negative-alert preference. |
| Yes / No response → Unable to respond | The result is unknown, not **No**, and has no yes/no response ID. The example bank notification explains the timeout without making a claim about the customer's funds. |

Use the [review page](/docs/review-combined-cbpii) to inspect primary routes. The simulator does not test real authentication, token issuance, response timing or concurrent checks.

## Verify roundels

1. On desktop and mobile, run **Consent setup** and **Re-authentication**. Check **8–13** from issuer review through the return to the issuer, and **4** only on success. On re-authentication, check **14** and **15** at the start.
2. Run **Yes / No response** on both networks. Check **5** on the background request, **6** for a completed result and **7** when availability is unknown.
3. On **Consent setup**, check **16** at account identification. Confirm it does not appear in **Re-authentication**. Open each roundel and follow **Source** to the [Combined CBPII reference](/docs/combined-cbpii#source-roundel-coverage) to compare the combined and published numbers.