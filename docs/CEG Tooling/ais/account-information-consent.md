---
title: Account Information Consent
excerpt: >-
  Follow the AIS consent journey and trace each wireframe callout to its CEG
  checklist requirement or customer experience consideration.
---
Follow the account information consent journey from bank selection through to the provider’s confirmation, and see which CEG requirements apply at each step.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Account Information Consent](https://standards.openbanking.org.uk/customer-experience-guidelines/account-information-services/account-information-consent/latest/) |
| Checklist | [CEG Checklist Reference](https://standards.openbanking.org.uk/wp-content/uploads/2024/06/Customer-Experience-Guidelines-Checklist-Version-v4.0-Final.xlsx) |
| Interactive journey | [Open the interactive journey](/docs/interactive-account-information-consent) |

## User journey

1. The customer identifies their account servicing payment service provider (ASPSP, typically their bank) to the account information service provider (AISP).
2. The AISP explains the data request and obtains the customer’s consent before redirecting them to the ASPSP.
3. The ASPSP authenticates the customer and lets them select the accounts to share. It does not ask the customer to give consent again.
4. The customer returns to the AISP, which should confirm that the request succeeded.

For ongoing access, the customer reconfirms consent with the AISP every 90 days. This is separate from the initial consent journey and is not routine re-authentication with the ASPSP.

## Wireframes

Open the [interactive journey](/docs/interactive-account-information-consent) to select the numbered markers (roundels) on each screen. Compare it with the [published wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/10.-Z-3.1.1-Account-Information-Consent.png). The headings below use the published roundel numbers; the checklist references are separate. These summaries preserve the distinction between **must** and **should**; consult the published source for the full wording.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

The AISP **must** ask the customer to identify their ASPSP before requesting consent so the request reflects the ASPSP’s data capabilities. The ASPSP **must** make those capabilities available to third-party providers.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 12 |

The AISP or customer-facing entity **must** explain why it needs the data, whether anyone else will have access, what period the request covers, and when consent expires. The AISP **must** show its trading or brand name at consent setup and revocation, or its registered name if that is the only name it trades under.

If a customer-facing agent acts for the AISP, the agent **must** disclose that relationship and identify the AISP. The AISP **must** put the agent’s company name in the software statement’s `On behalf of` field. It **must not** use that field for its technical service provider.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 13b |

The AISP **must** request only the data it needs for the service and describe it using Open Banking Limited’s recommended structure and wording. It **must** show data in groups (data clusters) that the customer can expand to see individual data permissions. It **should** show only clusters relevant to the product types covered and clarify which products each permission applies to.

### 4. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

The AISP **should** explain that the customer needs to reconfirm consent with the AISP every 90 days to continue using the service. It **should** explain that the customer does not need to re-authenticate with their ASPSP routinely, although re-authentication may apply in permitted circumstances.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

The AISP **should** tell the customer on the redirection screen that they’ll be taken to their ASPSP to authenticate for account access.

### 6. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required | — |

The ASPSP **must** show the third-party provider’s trading or brand name (the Client Name in the software statement) during authentication and on access dashboards. It does not need to show a different registered company name. If an agent acts for the provider and the AISP has supplied the agent’s name in the software statement, the ASPSP **must** show it as well.

### 7. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 13a |

If the ASPSP offers the customer a way to review the data they agreed to share, it **must** use Open Banking Limited’s recommended structure and wording. It **must not** show this supplementary information by default.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 2 |

The ASPSP **must not** ask the customer to confirm consent they already gave to the AISP. Selecting which accounts to share is not a second consent step.

### 9. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

The ASPSP **should** show the status of the request before redirecting the customer and tell them they’ll return automatically to the AISP.

### 10. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 18 |

The AISP **should** tell the customer that the account information request completed successfully.

## Published item 11: Agent disclosure

Item 11 has no roundel on the published wireframe. It says that if an agent acts for the AISP, the customer **must** be told in the context of [item 2](#2-ceg-checklist-requirement) and **should** be told in the context of [item 5](#5-cx-consideration).