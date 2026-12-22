---
title: Consent for Confirmation of Funds – CoF
excerpt: >-
  Trace both consent steps for funds checks against the published CBPII Customer
  Experience Guidelines.
hidden: false
---
Follow how a customer authorises a card issuer to request funds checks and separately authorises their account provider to answer those requests.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Consent for Confirmation of Funds – CoF](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/consent-for-confirmation-of-funds/latest/) |
| Service | CBPII |

A card-based payment instrument issuer (CBPII) asks for permission to request a Confirmation of Funds (CoF) check. The account servicing payment service provider (ASPSP), such as a bank, separately asks for permission to respond. A later check answers yes or no for a specific amount after the customer initiates a transaction using the issued instrument. It does not reveal a balance, reserve funds or initiate a payment. The issuer must not store the response or reuse it for another purpose.

1. Give the card issuer explicit consent to request a funds check.
2. Authenticate with the account provider and choose whether to give it explicit consent to respond for the named issuer and account.
3. Return to the issuer. If setup succeeds, confirm that access is set up, not that funds are available.

[Run the interactive journey](doc:interactive-consent-for-confirmation-of-funds) or [review the numbered screens](doc:review-consent-for-confirmation-of-funds).

## CEG Checklist Requirements & CX Considerations

The headings use the published screen marker numbers. The checklist references are separate. Follow the distinction between **must** and **should** in each item.

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 34 (as shown in the consent guideline) |

The issuer must accept payment account details in at least one supported format, such as account number and sort code or IBAN. Verify the cross-reference before recording compliance: the separate [Yes / No Response guideline](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/confirmation-of-funds-y-n-response/latest/) uses reference 34 for the response requirement.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

The issuer must give the customer enough information to decide before asking for consent. Explain the purpose of the check, what a yes/no answer reveals, how long consent lasts and how to revoke it.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8, 32 |

The issuer must ask for explicit consent in clear terms. Show the account identifier and/or selected provider, the account name if supplied, and the expiry if set. Mask a selected identifier; leave a manually entered identifier visible for verification.

### 4. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard redirection screen and message when sending the customer to the account provider.

### 5. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 1 |

The account provider must apply strong customer authentication (SCA), with no more steps than it uses when the customer authenticates directly.

### 6. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

The account provider can explain that authentication lets the customer continue setting up funds checks.

### 7. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 31 |

Before receiving the first request from the issuer, the account provider must obtain explicit consent to respond for that issuer and account. Show the issuer, account name and identifier, and whether consent is ongoing or expires.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | — |

The account provider should explain that it answers only yes or no for the requested amount, without sharing the balance or blocking funds. Explain how to revoke consent in the Access Dashboard and mention request history where available.

### 9. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | — |

The account provider should let the customer review the information from items 7 and 8 on the same screen and give **Proceed** and **Cancel** equal prominence.

### 10. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Follow the return redirection guidance when sending the customer back to the issuer.

### 11. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | — |

The issuer should confirm successful setup. It may also show the account identifier, optionally masked, and the expiry date if one applies.