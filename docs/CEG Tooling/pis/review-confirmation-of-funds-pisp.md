---
title: 'Review: Confirmation of Funds for PISPs'
excerpt: >-
  Review the funds-check routes, source mapping and separate initiation
  outcomes.
hidden: true
---
Check that the Confirmation of Funds simulation distinguishes funds availability from initiation before marking it live.

1. Select **Reload from ReadMe**. Verify that the explorer loaded the Confirmation of Funds for PISPs wireframes and guidance, then resolve any errors in **Checks**.
2. In **Traceability: roundels to CEG guidance**, check items 1–9. Verify that item 6 covers a direct **Yes/No**, item 7 covers the bank-data alternative, and both link to checklist refs **29a, 29b**.
3. Use the scenario matrix to check that **Yes then submit**, **Bank provides data** and **No then recheck permitted** reach **Payment initiation accepted**. Check that **No then submit** reaches **Payment initiation rejected** and the other two paths reach **Payment not submitted**. A rejection or non-submission is the expected outcome for those scenarios.
4. Follow the [validation guide](/docs/validate-confirmation-of-funds-pisp) to verify the messages and repeat-check restrictions.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="confirmation-of-funds-pisp-wireframes" />