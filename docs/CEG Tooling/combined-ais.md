---
title: 'Combined AIS: Roundel Reference'
excerpt: >-
  Compare consent, authentication, and account access across the two AIS
  journeys.
---
Compare how customers give consent, authenticate and select accounts in the two Account Information Services (AIS) journeys.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published source | [Account Information Consent](https://standards.openbanking.org.uk/customer-experience-guidelines/account-information-services/account-information-consent/latest/), [AIS Access for PSUs from Corporate Entities](https://standards.openbanking.org.uk/customer-experience-guidelines/account-information-services/ais-access-corporate-entities/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |

1. Open the [combined simulator](/docs/interactive-combined-ais) and select a **Variant**.
2. Choose a device, agent and scenario. For corporate access, also choose how to authenticate.
3. Compare the outcome with the corresponding original: [Account Information Consent](/docs/account-information-consent) or [AIS Access for PSUs from Corporate Entities](/docs/ais-access-corporate-entities).

In both variants, the account information service provider (AISP) explains what it needs and why. The account servicing payment service provider (ASPSP, typically the bank) authenticates the customer and asks them to select accounts. In the corporate variant, a request may need further authorisation from the organisation. A request received is not the same as access granted.

## CEG Checklist Requirements & CX Considerations

These markers are local to the combined simulator. Use the original guidance above for the numbering used in each published wireframe.

### 1 Identify the account provider

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

Let the customer identify their account provider before they give consent. The roundel is attached to the provider list, where the customer makes that choice. The [original corporate guidance](/docs/ais-access-corporate-entities) covers provider search separately.

### 2 Explain the request

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 12 |

Explain why the AISP wants access, the benefit to the customer and what they are agreeing to. Identify the AISP and any agent acting for it.

### 3 Show the requested data

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 13b |

Let the customer expand the data groups to review what the AISP is asking to access.

### 4 Explain reconfirmation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain 90-day reconfirmation with the AISP separately from initial consent and routine bank re-authentication.

### 5 Identify who requested access

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer where they will authenticate, and identify the AISP and applicable agent in the authentication journey.

### 6 Select accounts at the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 2, 13a |

Ask which accounts the customer wants to share, not whether they want to give consent again. Keep the data summary collapsed by default. In the corporate journey, account selection depends on the customer's authority to share.

### 7 Confirm successful access

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 18 |

Confirm successful access only when the AISP has received the information.

### 8 Show pending corporate authorisation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 13a |

Tell the customer that their account provider received the request and that further internal authorisation is needed. Do not say that the AISP has received the account information. This is [corporate AIS guidance item 6](/docs/ais-access-corporate-entities#6-ceg-checklist-requirement), not the successful completion message.

Use the [review page](/docs/review-combined-ais) to inspect the paths and the [validation guide](/docs/validate-combined-ais) to compare outcomes.