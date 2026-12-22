---
title: 'Review: Confirmation of Funds Yes / No Response'
excerpt: >-
  Map the closed-loop and open-loop funds-check callouts to checklist references
  33 and 34.
hidden: true
---
Compare the simulated background check with the four CoF callouts in the [published Open Banking guideline](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/confirmation-of-funds-y-n-response/latest/).

| Network | Request callout | Response callout | Review focus |
| --- | --- | --- | --- |
| Closed loop | 1 → checklist 33 | 2 → checklist 34 | Check the transaction trigger, request fields and immediate yes/no response with a distinct audit ID. |
| Open loop | 3 → checklist 33 | 4 → checklist 34 | Verify that the same request and response requirements apply. |

These callouts are not the full transaction diagram’s step numbers. The **Unable to respond** path illustrates a failed check, not another published response callout. Review notifications as recommendations, separate from the mandatory response fields. The simulator focuses on the issuer-to-account-provider exchange, not the wider network payment flow.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="confirmation-of-funds-y-n-response-wireframes" />

[Run the validation checks](doc:validate-confirmation-of-funds-y-n-response).