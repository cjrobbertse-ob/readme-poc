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

These markers are local to the combined simulator. The source coverage table below maps them to the numbering used in each published wireframe.

### 1 Identify the account provider

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

AISPs **must** ask the PSU to identify their ASPSP before requesting consent so that the consent request can be constructed in line with the ASPSP’s data capabilities (which the ASPSP must make available to all TPPs). ASPSP Implementation guides, which are located on the Open Banking Developer Zone will have information about the ASPSP’s data capabilities. This roundel marks the standard provider list; roundel 9 covers corporate provider search.

### 2 Explain the request

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 12 (standard); 8, 12 (corporate) |

AISPs **must** provide PSUs with sufficient information to enable PSUs to make an informed decision, for example, detail the purpose for which the data will be used (including whether any other parties will have access to the information) the period over which it has been requested and when the consent for the account information will expire (consent could be on-going or one-off).

AISPs **must** display the company’s trading name/brand name (i.e. the Client Name) to the PSU during the setup and revocation of consent. If the AISP is only trading with its registered company name then it **must** display that name to the PSU.

If the AISP is not the customer-facing entity and there is an Agent who is acting on behalf of the AISP, then the Agent **must** make the PSU aware that they are acting as an agent on behalf of the AISP and **must** also, display the AISP’s full trading name/brand name or registered company name whichever is the customer-facing brand of the AISP.

AISPs **must** also populate the Agent company name in the ‘On behalf of’ field of the software statement, in order to inform the ASPSP about the agency relationship and allow the ASPSP to be able to display this information to the PSU (please refer to item #5). Only in instances where there is an Agent acting on behalf of the AISP, the ‘On Behalf of’ name **must** be displayed to the PSU. AISPs **must not** populate the ‘ On behalf of’ field with the details of their TSP.

The customer-facing entity **must** provide PSUs with sufficient information to enable them to make an informed decision. For example, detail the purpose for which the data will be used (including whether any other parties will have access to the information), the period over which it has been requested and when the consent for the account information will expire (consent could be ongoing or one-off).

For examples of what names should be displayed, please refer to **_Consent Dashboard & Revocation Examples \[Note - need to add link before going live]_**.

### 3 Show the requested data

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 13b |

The AISP **must** provide the PSU with a description of the data being requested using the structure and language recommended by OBL following customer research (see Data Cluster Structure & Language below) and ensure that this request is specific to only the information required for the provision of their account information service to the PSU.

The AISP **must** present the data at a Data Cluster level and allow the PSU to expand the level of detail to show each Data Permission. The AISP **should** only present those data clusters relevant for the product type in question. Where the request is for multiple product types then the detail shown in the data cluster **should** explain to the customer the product types to which it applies or state that it is shared across multiple product types.

Once PSU has consented, the PSU will be directed to their ASPSP. Please refer to **_Effective use of redirection screens_** for relevant messaging.**_\[Note - need to add link before going live]_**.

### 4 Explain reconfirmation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

The AISP **should** make the PSU aware that every 90 days the PSU need to reconfirm their consent to the AISP in order to use their service.

The AISP **should** also inform the PSU that they no longer are required to re-authenticate with their bank unless there are permitted circumstances.

### 5 Explain the redirect to the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

The AISP **should** make the PSU aware on the inbound redirection screen that they will be taken to their ASPSP for authentication for account access.

### 6 Select accounts at the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 2, 13a |

ASPSPs **must** display the TPPs’ trading name/brand name (i.e. the Client Name in the software statement) to the PSU during authentication screens and on any Access Dashboards. They do not need to display the registered company name of the TPP even if it is different.

If there is an Agent acting on behalf of the TPP, ASPSPs **must** also display the Agent company name (as captured in the ‘On behalf of’ field of the software statement) to the PSU. (Please note that ASPSPs can show the Agency/On Behalf field only in cases where this information has been provided by AISPs).

For examples of what names should be displayed, please refer to **_AIS Access Dashboard & Revocation Examples_**. **_\[Note - need to add correct link before going live]_**

### 7 Confirm successful access

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

The AISP **should** confirm the successful completion of the account information request to the PSU.. See [standard AIS roundel 10](/docs/account-information-consent#10-cx-consideration).

### 8 Show pending corporate authorisation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 13a |

The AISP **must** confirm to the PSU:

- The successful completion of the account information request.
- The request for access has been received by their ASPSP but is subject to further internal authorisation.

&#x20;This is [corporate AIS guidance item 6](/docs/ais-access-corporate-entities#6-ceg-checklist-requirement), not the successful completion message.

### 9 Find the account provider

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

The AISP **should** ask the PSU to identify their ASPSP before requesting consent so that the consent request can be constructed in line with the ASPSP’s data capabilities (which the ASPSP **must** make available to all TPPs). ASPSP implementation guides, which are located on the Open Banking Developer Zone will have information about the ASPSP’s data capabilities. See [corporate AIS roundel 1](/docs/ais-access-corporate-entities#1-cx-consideration).

### 10 Identify the requester at the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 2 |

ASPSPs **must** display the TPPs’ trading name/brand name (i.e. the Client Name in the software statement) to the PSU during authentication screens and on any Access Dashboards. They do not need to display the registered company name of the TPP even if it is different.

If there is an Agent acting on behalf of the TPP, ASPSPs **must** also display the Agent company name (as captured in the ‘On behalf of’ field of the software statement) to the PSU. (Please note that ASPSPs can only show the Agency/On Behalf field only in cases where this information has been provided by AISPs).

For examples of what names **should** be displayed, please refer to **_AIS Access Dashboard – Revocation (Examples).\[Note - need to add link before going live]._**

&#x20;Compare [standard AIS roundel 6](/docs/account-information-consent#6-ceg-checklist-requirement) and [corporate AIS roundel 5](/docs/ais-access-corporate-entities#5-ceg-checklist-requirement).

### 11 Keep the data summary collapsed

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

If the ASPSP provides an option for the PSU to view the data they have consented to share with the AISP as supplementary information, this **must** be done using the structure and language recommended by OBL following customer research (see Data Cluster Structure & Language below). Display of such information **must** not be provided to the PSU as a default. See [standard AIS roundel 7](/docs/account-information-consent#7-cx-consideration).

### 12 Explain the return to the provider

| Type             | Classification | Checklist ref |
| ---------------- | -------------- | ------------- |
| CX Consideration | Recommended    | —             |

ASPSP **should** have an outbound redirection screen which indicates the status of the request and informs the PSU that they will be automatically taken back to the AISP.. See [standard AIS roundel 9](/docs/account-information-consent#9-cx-consideration).

### 13 Confirm successful corporate access

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 13a |

The AISP **must** confirm to the PSU:

- The successful completion of the account information request
- The request for access has been received by their ASPSP but is subject to further internal authorisation.

See [corporate AIS roundel 6](/docs/ais-access-corporate-entities#6-ceg-checklist-requirement). The same source roundel covers the pending outcome (combined roundel 8), which does not confirm access.

### 14 Confirm account selection and redirect to AISP

| Type                      | Classification | Checklist ref |
| ------------------------- | -------------- | ------------- |
| CEG Checklist Requirement | Required       | 2             |

ASPSPs **must not** seek confirmation of the consent that has already been provided by the PSU to the AISP.

Once the PSU has selected the account(s), refer to section **_Effective use of redirection screens_** for redirection messaging. **_\[Note - need to add link before going live]._**

## Source roundel coverage

| Source | Published → Combined |
| --- | --- |
| [Account Information Consent](/docs/account-information-consent) | 1 → 1; 2 → 2; 3 → 3; 4 → 4; 5 → 5; 6 → 10; 7 → 11; 8 → 6; 9 → 12; 10 → 7 |
| [Corporate AIS](/docs/ais-access-corporate-entities) | 1 → 9; 2 → 2; 3 → 3; 4 → 4; 5 → 10 and 6; 6 → 8 or 13, depending on the outcome |

Standard AIS guidance item 11 covers agents in writing only; the original wireframe does not have a corresponding roundel.

Use the [review page](/docs/review-combined-ais) to inspect the paths and the [validation guide](/docs/validate-combined-ais) to compare outcomes.