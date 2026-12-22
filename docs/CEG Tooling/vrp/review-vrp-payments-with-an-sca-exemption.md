---
title: 'Review: VRP Payments with SCA Exemption'
excerpt: >-
  Review consent setup, later payment outcomes, and the mapping to published
  guidance.
hidden: true
---
Check that the simulation distinguishes mandatory strong customer authentication at consent setup from an exemption for a later payment.

1. Select **Reload from ReadMe**. Verify that the explorer loaded the VRP consent and payment wireframes and guidance, then resolve any errors in **Checks**.
2. In **Traceability: roundels to CEG guidance**, check setup items 1–9 and 12–15. Check payment markers 101–104 against published payment items 1–4. Setup items 10 and 11 and payment item 3a are written-only.
3. Use the scenario matrix to check both account selection routes and the five later payment scenarios. Only **Eligible payment** should reach **Payment initiated**. The bank-required authentication path should show that the unattended attempt did not initiate.
4. Open **View sample terms** manually and check that you can return to consent. Use the [validation guide](/docs/validate-vrp-payments-with-an-sca-exemption) for the expected messages and limits.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="vrp-payments-with-an-sca-exemption-wireframes" />