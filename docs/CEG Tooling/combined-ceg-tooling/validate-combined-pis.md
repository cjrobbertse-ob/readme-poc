---
title: 'Validate: Combined PIS'
excerpt: Test options, cancellation and outcomes for all combined PIS variants.
hidden: true
---
Check that each Combined PIS variant reaches the expected outcome and keeps the distinctions shown in the original journeys.

1. Open the [combined simulator](/docs/interactive-combined-pis) and the matching [original simulator](/docs/combined-pis#source-journeys) in separate tabs.
2. Run every listed option combination in both device views. Select **Restart** after changing options. Check that unrelated options have no effect.
3. Run each **Proceed** and **Cancel** path separately. Check that cancelling before submission does not produce a success status. Where saving is offered, check both choices and confirm that neither stores data.

| Variant | Paths and expected outcomes |
| --- | --- |
| Account Selection at PISP | Try saved account, manually entered sample account and bank selection. Check that bank selection in this variation comes before authentication. Test ordinary initiation, failed authentication and supplementary overdraft review. The ordinary complete-order path has no second bank confirmation; the overdraft path shows both **Proceed** and **Cancel**. |
| Account Selection at ASPSP | Try the sample banks. Verify that debit-account selection comes after successful authentication and requires a decision to proceed. Failed authentication must not reach account selection. |
| Scheduled Payments | Check 15 June 2027 for the requested date and 16 June 2027 for the changed date. The changed date requires a decision. Scheduled does not mean executed. |
| Standing Orders | Run both terms with both date scenarios. Check the initial GBP 25.00 and later GBP 30.00 monthly payments. Only the example October date changes, after review. Setup does not confirm that any instalment ran. |
| International Payments | Run both quotes with complete and missing beneficiary details. Verify the address is supplied before authentication when missing, and distinguish the estimated total from the final sample total. |
| Bulk or Batch Payments | Run complete and incomplete bulk and batch paths. Missing bulk details trigger debit-account selection; missing batch details trigger entry of a shared scheme and date. The accepted group is not settled. |
| Multi-authorisation Payments | Compare PISP account selection, bank account selection and a complete order without supplementary information. Check the 1-of-2 pending status before simulating the second approval. Neither status confirms settlement. |
| Confirmation of Funds for PISPs | Run **Yes then submit**, **No then stop**, **No then submit**, **Bank provides data**, **No then recheck permitted** and **No then recheck unavailable**. After authentication, check that the stage indicator shows **Return to provider**, then **Check funds**, then **Show outcome**. No payment is submitted before the funds-check result. Check that submitting after **No** reaches a separate rejection, only the permitted path can repeat, and the expired-authentication path submits nothing. |
| Payment Refunds | Run **Refund possible** with **Allow** and **Decline**, and **Refund not realistically possible**. Payment can proceed after either permission choice. Verify that the provider receives sample routing details only when allowed and that no refund is issued. |

## Check roundels and source links

1. In both **Mobile app** and **Desktop browser**, select **Account Selection at PISP → Payment initiated → Saved account** and select **Restart**. Check that roundel **8** appears on the opening screen and opens consent guidance with a link to PISP item **3**. Continue and check for roundels **9**, **10**, **11** and **12**, in that order.
2. Switch to **Confirmation of Funds for PISPs → Yes then submit** and select **Restart**. Check that the opening screen shows **13**, not **8**, and that its guidance links to funds-check item **1**. Continue and check for **14**, **15**, **16** and **5** on the redirect, authentication, return and funds-check request screens. On the result screen, check that **19** links to funds-check item **6**. Repeat with **Bank provides data** and check that **20**, not **19**, appears on the result screen and links to item **7**.
3. On the [review page](/docs/review-combined-pis), select **Reload from ReadMe**. In **Traceability: roundels to CEG guidance**, check that every configured marker resolves to an entry and none is marked **Missing**. The combined numbers can differ from the originals; compare the guidance and links rather than the numbers.

These checks validate simulator behaviour, not a live Open Banking implementation.