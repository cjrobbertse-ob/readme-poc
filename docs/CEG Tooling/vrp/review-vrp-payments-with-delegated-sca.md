---
title: 'Review: VRP Payments with Delegated SCA'
excerpt: >-
  Review setup and payment authentication routes, outcomes and guidance
  mappings.
hidden: true
---
Check that the simulator requires separate authentication for every later payment, even within limits.

1. Select **Reload from ReadMe**. Verify that the explorer loaded the delegated SCA wireframes and guidance, then resolve any errors in **Checks**.
2. In **Traceability: roundels to CEG guidance**, check setup items 1–9 and 12–15 and payment markers 101–106, which map to published payment items 1–6. Setup items 10 and 11 and payment item 5a are written-only.
3. Use the scenario matrix to verify that only **Within limits** reaches **Payment initiated**. Incomplete authentication must reach **Payment not submitted**. Both rejection scenarios must reach **Payment not initiated** and display the correct reason.
4. Manually check **View sample terms** and **Leave without authenticating**. Use the [validation guide](/docs/validate-vrp-payments-with-delegated-sca) to confirm what each path shows.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="vrp-payments-with-delegated-sca-wireframes" />