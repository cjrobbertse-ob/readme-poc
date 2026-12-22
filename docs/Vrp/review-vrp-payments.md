---
title: 'Review: Variable Recurring Payments'
excerpt: >-
  Map the merged wireframes to the three source journeys and review the options
  matrix.
---
Review the combined VRP simulator against the three published journeys before marking it **Live**.

1. Select **Reload from ReadMe**. Verify that the explorer loads `vrp-payments-wireframes` and `vrp-payments`, then resolve errors in **Checks**.
2. Use the mapping below to compare numbered markers with the corresponding source.
3. Review **Main path for every combination of options**: 22 variant, account and scenario combinations per device, or 44 across both device views. The matrix follows primary controls. Manually try **View sample terms** and **Leave without authenticating** too.
4. Follow the [validation guide](doc:validate-vrp-payments) and verify that switching variants and restarting uses the new variant’s routes.

| Variant | Published wireframes | Setup marker mapping | Payment marker mapping |
| --- | --- | --- | --- |
| SCA exemption | [Setup](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/PISP-VRP-1.3-SCA-exemption-account-selection-@PISP.png), [payment](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/1Z-6.1.1-Variable-Payments-with-SCA-exemption-2.png) | 1–9 and 12–15 match; 10 and 11 are written-only. | 101–104 map to written items 1–4; 3a is written-only. |
| Sweeping access | [Setup](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-6.1.5-Sweeping-Consent-setup-account-selection-@PISP-1.png), [payment](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/1Z-6.1.5-Sweeping-Variable-Payments-with-SCA-exemption-2.png) | 1–10 match. Combined 16 maps to setup item 12 (Trusted Beneficiaries); combined 12–15 map to setup items 13–16. Item 11 is written-only. | 101–104 map to written items 1–4, not the numbering in the image. Item 3a is written-only. |
| Delegated SCA | [Setup](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/PISP-VRP-3.3-Delegated-SCA-account-selection-@ASPSP.png), [payment](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/VRP-Payments-with-delegated-SCA-1.png) | 1–9 and 12–15 match; 10 and 11 are written-only. | 201–206 map to written items 1–6; 5a is written-only. |

[Read the checklist guidance and all three published sources](doc:vrp-payments).

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="vrp-payments-wireframes" />