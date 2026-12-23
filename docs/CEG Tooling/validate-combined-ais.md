---
title: 'Validate: Combined AIS'
excerpt: Compare the combined AIS scenarios with their original outcomes.
hidden: true
---
Check that the combined AIS simulator offers the right options and reaches the expected outcome for each original journey.

1. Open the [combined simulator](/docs/interactive-combined-ais) and the matching original validation guide in separate tabs: [Account Information Consent](/docs/validate-account-information-consent) or [Corporate AIS access](/docs/validate-ais-access-corporate-entities).
2. Test each variant with and without an agent. When you select an agent, confirm that both the agent and the AISP are identified in the request and bank screens.
3. Try both device views. Confirm that Corporate AIS access offers biometrics on **Mobile app**, QR on **Desktop browser**, and password and one-time passcode on both. Account Information Consent uses simulated bank authentication in both views. Select **Restart** after changing options.
4. Run the scenarios below. Also select **Cancel** during consent, authentication and account selection, and confirm that the request ends without sharing data.

| Variant | Scenario | Expected result |
| --- | --- | --- |
| Account Information Consent | Access granted | The AISP confirms that it received the requested data for the selected accounts. |
| Corporate AIS access | Access granted (published wireframe) | The AISP confirms access after the customer selects eligible accounts. |
| Corporate AIS access | Request received – awaiting corporate authorisation | The AISP acknowledges the request without granting access or displaying account data. |
| Both | Authentication fails | The customer cannot proceed to account selection. No data is shared. For corporate access, repeat with every available authentication method. |
| Corporate AIS access | No eligible accounts | The bank reports that the customer has no business accounts they are authorised to share. |
| Corporate AIS access | Request rejected by organisation policy | The organisation blocks the request after account selection. No data is shared. |
| Corporate AIS access | ASPSP unavailable | The journey stops during redirection, before authentication. No data is shared. |

Check that the data summary at account selection is collapsed by default. Try confirming without a selected account and verify that you cannot continue. Use the [review page](/docs/review-combined-ais) to check every primary path.

## Verify roundels

1. Run **Account Information Consent** and check roundels **10** at bank authentication, **11** at account selection, **12** on return and **7** on success.
2. Run **Corporate AIS access** on desktop and mobile. Check **9** on provider search, **10** on bank authentication with and without an agent, and **13** on success. On the pending path, check **8** instead of **13**.
3. Open each roundel and follow **Source** to the [Combined AIS reference](/docs/combined-ais#source-roundel-coverage). Use its coverage table to compare the local number with the published number.