---
title: 'Validate: Account Information Consent'
excerpt: >-
  Compare the Account Information Consent simulation with the published CEG
  wireframe and verify its numbered markers.
hidden: true
---
Compare the interactive Account Information Consent journey with the [published Open Banking guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/account-information-services/account-information-consent/latest/) before making the journey live.

![Published CEG wireframe for Account Information Consent, showing numbered roundels 1–10](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/10.-Z-3.1.1-Account-Information-Consent.png)

1. Select **Access granted** in the interactive journey and follow the screens from account provider selection to success.
2. Open each roundel and compare its guidance with the published item. Check the checklist reference separately from the roundel number.
3. Repeat with **Agent acting for the AISP** and confirm the agent and AISP are both identified where applicable. Then try **Authentication fails** and verify that no accounts are shared.

| Where to check | Published roundels | Expected behaviour |
| --- | --- | --- |
| Select account provider | 1 → checklist 8 | The customer identifies their account provider before giving consent. |
| Review data request | 2 → checklist 12; 3 → checklist 13b; 4 → CX consideration | The AISP explains the request, shows expandable data groups, and explains 90-day reconfirmation as separate from initial consent. |
| Redirect and authenticate | 5 and 6 → CX considerations | The customer knows they’re going to their account provider to authenticate. The account provider identifies the third-party provider and applicable agent. |
| Select accounts | 7 → checklist 13a; 8 → checklist 2 | The data summary is collapsed by default. The bank asks which accounts to share, not whether to consent again. |
| Return to AISP | 9 → CX consideration | The bank shows the request status and explains that the customer will return automatically. The simulator uses a Continue button for this handoff. |
| Access granted | 10 → checklist 18 | The AISP confirms that the request succeeded. |

Published item 11 covers agent disclosure and has no numbered marker in the source image. Check it against the [guidance page](/docs/account-information-consent), not against the wireframe.

<CEGJourneyExplorer catalogue="ceg-journeys-catalogue" journey="account-information-consent-wireframes" />