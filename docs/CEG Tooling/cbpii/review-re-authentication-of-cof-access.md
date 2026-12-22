---
title: 'Review: Re-Authentication of CoF Access at the ASPSP'
excerpt: >-
  Map the 12 restoration screen markers to the published guidelines and
  checklist references.
hidden: true
---
Compare the simulated restoration flow with the 12 screen markers in the [published Open Banking guideline](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/re-authentication-of-cof-access/latest/).

| Stage | Screen markers | Review focus |
| --- | --- | --- |
| Card issuer | 1–4 | Explain why the customer needs to re-authenticate, then show the original masked account and consent duration. Items 3 and 4 map to checklist refs 8 and 8, 32 respectively. |
| Handoff and authentication | 5–7 | Redirect to the account provider and explain the purpose of SCA. Item 6 maps to checklist ref 1. |
| Account provider review | 8–10 | Show the issuer, account and duration; explain what funds checks reveal; and give Proceed and Cancel equal prominence. Item 8 maps to checklist ref 31. |
| Return and outcome | 11–12 | Show the return to the issuer, then confirm restoration only on success. |

Review the cancellation screens as illustrative variations. They show that authentication alone does not restore access. The simulation keeps the sample expiry unchanged; the published guidance allows the issuer to change it.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="re-authentication-of-cof-access-wireframes" />

[Run the validation checks](doc:validate-re-authentication-of-cof-access).