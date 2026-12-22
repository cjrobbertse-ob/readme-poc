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
3. Use the scenario matrix to check that **Payment initiated** reaches the PISP’s confirmation without a second bank confirmation, and **Authentication fails** ends without initiating a payment. Then use the [validation guide](/docs/validate-single-domestic-payments-acc-selection-pisp) to compare the screens with the source.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="single-domestic-payments-acc-selection-pisp-wireframes" />