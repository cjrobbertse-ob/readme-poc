---
title: 'Review: Account Selection at PISP'
excerpt: >-
  Check the journey’s routes, payment outcomes and roundel-to-guidance mapping
  before release.
hidden: true
---
Check the Account Selection at PISP journey for broken routes, missing checklist links, and incorrect payment outcomes before marking it live.

1. Select **Reload from ReadMe**, then check that the tool loaded the Account Selection at PISP wireframes and guidance. Resolve any errors in **Checks**.
2. Verify that **Traceability: roundels to CEG guidance** lists roundels 1–12. Published item 6a is a text-only note and should not have a marker. The simulated handoff screens carry roundels 5 and 9, which the source depicts as arrows rather than standalone screens.
3. Use the scenario matrix to check the primary saved-account path for **Payment initiated** and **Authentication fails**. The matrix follows primary buttons; it does not cover every on-screen branch.
4. Use the [validation guide](/docs/validate-single-domestic-payments-acc-selection-pisp) to test the manual-entry and bank-selection branches, both save-details choices, and the authentication-failure outcome from each account-selection method.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="single-domestic-payments-acc-selection-pisp-wireframes" />