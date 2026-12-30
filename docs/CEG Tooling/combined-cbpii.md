---
title: 'Combined CBPII: Roundel Reference'
excerpt: Compare the original CBPII consent, response and re-authentication journeys.
---
Compare how you set up, use, and restore Confirmation of Funds (CoF) access in the three card-based payment instrument issuer (CBPII) journeys.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published source | [Consent setup](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/consent-for-confirmation-of-funds/latest/), [Yes / No response](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/confirmation-of-funds-y-n-response/latest/), [Re-authentication](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/re-authentication-of-cof-access/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |

1. Open the [combined simulator](/docs/interactive-combined-cbpii) and choose a variant. Each variant starts independently; completing setup does not run the funds-check variant.
2. Compare the setup or restoration decision with the funds-check result. The issuer can request a check only after the customer starts a card transaction and the applicable permissions are in place.
3. Use the [validation guide](/docs/validate-combined-cbpii) to compare the result with the relevant original journey.

The card issuer requests a check. The account servicing payment service provider (ASPSP, typically the bank) answers yes or no for the requested amount. A check does not reveal the balance, reserve funds, or establish a payment outcome.

## CEG Checklist Requirements & CX Considerations

Markers below are local to this simulator. Use the original pages for the published numbering and exact checklist mappings: [Consent setup](/docs/consent-for-confirmation-of-funds), [Yes / No response](/docs/confirmation-of-funds-y-n-response), and [Re-authentication](/docs/re-authentication-of-cof-access).

### 1 Explain the issuer request

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8, 32 |

**PSU Consent to CBPII** CBPIIs **must** provide PSUs sufficient information to enable them to make an informed decision about whether to consent to the CBPII making CoF requests to their ASPSP accounts. For example, the CBPII **should** provide details on the purpose for which the funds checks will be used (including whether any other parties will have access to the information) and clear and reassuring messages about what information will be made available from the ASPSPs. This **should** include information such as the following:

- Prior to making Confirmation of funds requests to their ASPSPs, CBPIIs **must** have been given explicit consent by PSUs.
- CBPIIs will only received a ‘yes/no’ answer about the availability of funds at PSUs’ account, sufficient to cover a specific amount of a CBPII transaction.
- The Confirmation of Funds Response will not be stored by CBPIIs.
- Confirmation received by CBPIIs cannot be used for any other purpose than the execution of the transaction for which the request is made.
- The period over which CoF consent is requested and the reasons why.
- How PSUs will be able to revoke their consent through the CBPII environment.

### 2 Authenticate at the account provider

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 1 |

Apply strong customer authentication without adding steps beyond the account provider's direct journey. Authentication alone does not grant permission or restore access.

### 3 Review bank permission separately

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 31 |

For initial setup, obtain the customer's explicit consent at the bank to answer requests from the named issuer for the selected account. This is separate from the customer's consent at the issuer. In both setup and restoration, show the requesting issuer, account name and identifier, and the expiry date or ongoing status. See [setup roundel 7](/docs/consent-for-confirmation-of-funds#7-ceg-checklist-requirement) and [restoration roundel 8](/docs/re-authentication-of-cof-access#8-ceg-checklist-requirement) for the source wording.

### 4 Confirm setup or restoration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Confirm successful setup or restoration without implying that a funds check ran. Do not show a success message when the customer cancels.

### 5 Trace the background request

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 33 |

Send the check only after the customer initiates the card transaction for that amount. Include the existing consent ID, transaction amount and currency, and a unique issuer request reference linked to the transaction. See the original request callout for [closed loop](/docs/confirmation-of-funds-y-n-response#1-ceg-checklist-requirement) or [open loop](/docs/confirmation-of-funds-y-n-response#3-ceg-checklist-requirement).

### 6 Report a completed funds check

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 34 |

The account provider must return **Yes** or **No** in the background without materially delaying the payment, with a unique response identifier for audit tracing. A timestamp is optional. The response identifier is not the issuer's request reference. A customer notification for **No** is recommended unless the customer has disabled negative-response alerts. It is separate from the response to the issuer. See the original response callout for [closed loop](/docs/confirmation-of-funds-y-n-response#2-ceg-checklist-requirement) or [open loop](/docs/confirmation-of-funds-y-n-response#4-ceg-checklist-requirement).

### 7 Explain an unavailable response

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

If the provider cannot respond, availability is unknown. Notify the customer and give the reason rather than reporting insufficient funds. See [customer notifications in the original guidance](/docs/confirmation-of-funds-y-n-response#customer-notifications-and-concurrent-checks).

### 8 Explain how the issuer uses funds checks

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | See source |

**ASPSP Supplementary Information** ASPSPs **should** provide some supplementary information in relation to their obligations for CoF requests and how these will be handled. This **may** include but not limited to the following:&#x20;

- ASPSPs will only respond with a ‘yes/no’ answer about the availability of funds at the PSUs’ account, sufficient to cover a specific amount of a CBPII transaction.
- ASPSPs are not permitted to provide additional account information (such as the account balance) or block funds on the PSU’s account for the CBPII transaction.
- PSUs may be able to view their history of Confirmation of Funds requests including the identity of CBPIIs which made CoF requests and the provided response, using their Access Dashboard at their ASPSPs.
- How PSUs will be able to revoke their consent from the ASPSP Access Dashboard.

### 9 Explain the redirect to the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer when they are being taken to their bank to authenticate. Compare setup roundel **4** and restoration roundel **5** in the original guidance.

### 10 State the purpose of authentication

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell customers whether they are authenticating to set up funds checks or to restore access. Compare setup roundel **6** and restoration roundel **7**.

### 11 Explain what the bank shares

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain what a yes or no response means, what it does not disclose, and where the customer can manage permission. Compare setup roundel **8** and restoration roundel **9**.

### 12 Give customers a clear choice

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Present proceeding and cancelling with equal weight. Explain what happens in either case. Compare setup roundel **9** and restoration roundel **10**.

### 13 Explain the return to the issuer

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell customers they are returning to the issuer. Do not imply permission was granted after cancellation. Compare setup roundel **10** and restoration roundel **11**.

### 14 Alert the customer that access ended

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Notify customers when the bank invalidates the previous access and restoration is needed. See [restoration roundel 1](/docs/re-authentication-of-cof-access#1-cx-consideration).

### 15 Explain how to restore access

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain why the customer needs to authenticate again and what will happen at the bank. Do not present restoration as routine periodic renewal. See [restoration roundel 2](/docs/re-authentication-of-cof-access#2-cx-consideration).

### 16 Identify the payment account at the issuer

| Type                      | Classification | Checklist ref |
| ------------------------- | -------------- | ------------- |
| CEG Checklist Requirement | Required       | 34            |

**Minimum Set of Parameters** CBPIIs **must** allow PSUs to enter their payment Account Identification details in at least one of the ways specified in the OBL V3 Read/Write API Specifications (e.g. account number and sort code – with additional roll number if required, IBAN, PAN, and other formats).

_Note 1: In some of the above cases, CBPIIs&#x20;_**_may_**_&#x20;also need PSUs to provide their ASPSP name so that CBPIIs can check whether ASPSPs will be able to match the account identifier to the underlying PSU payment account._

CBPIIs **could** also choose to allow PSUs to enter their payment account name.

_Note 2: The use of IBAN as an identification of the payer account for UK ASPSPs is not expected to be heavily used as account and sortcode are the main account identifiers used in the UK. IBAN however will be used by non UK ASPSPs implementing OBL standards and offering their services in the UK._

## Source roundel coverage

| Source | Published → Combined |
| --- | --- |
| [Consent setup](/docs/consent-for-confirmation-of-funds) | 1 → 16; 2 → 8; 3 → 1; 4 → 9; 5 → 2; 6 → 10; 7 → 3; 8 → 11; 9 → 12; 10 → 13; 11 → 4 |
| [Re-authentication](/docs/re-authentication-of-cof-access) | 1 → 14; 2 → 15; 3 → 8; 4 → 1; 5 → 9; 6 → 2; 7 → 10; 8 → 3; 9 → 11; 10 → 12; 11 → 13; 12 → 4 |
| [Yes / No response](/docs/confirmation-of-funds-y-n-response) | Closed loop: 1 → 5, 2 → 6. Open loop: 3 → 5, 4 → 6. Combined 7 is supplementary, not a published wireframe roundel. |

The combined consent setup illustrates account entry with read-only example fields, then leaves those details visible at issuer consent so the customer can verify them. Re-authentication shows the original masked account without repeating account entry.