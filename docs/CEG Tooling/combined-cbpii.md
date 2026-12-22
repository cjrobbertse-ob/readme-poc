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

Explain who will request checks, why, for which account and for how long. Show the masked identifier of a selected account and explain how to revoke permission. For restoration, explain why the previous access ended and show the original account and applicable duration.

### 2 Authenticate at the account provider

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 1 |

Apply strong customer authentication without adding steps beyond the account provider's direct journey. Authentication alone does not grant permission or restore access.

### 3 Review bank permission separately

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 31 |

For initial setup, the bank must obtain explicit consent before answering the first request from each issuer. For restoration, show the requesting issuer, account name and identifier, and the expiry date or ongoing status on the bank's review screen. See [re-authentication item 8](/docs/re-authentication-of-cof-access#8-ceg-checklist-requirement). For the accompanying guidance on what the bank shares and how it presents **Proceed** and **Cancel**, see re-authentication items 9 and 10.

### 4 Confirm setup or restoration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer whether setup or restoration succeeded. Do not imply a funds check was run. Run restoration when access needs to be restored, not as routine periodic renewal.

### 5 Trace the background request

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 33 |

Send the check only after the customer initiates the card transaction for that amount. Include the existing consent ID, transaction amount and currency, and a unique issuer request reference linked to the transaction. See the original request callout for [closed loop](/docs/confirmation-of-funds-y-n-response#1-ceg-checklist-requirement) or [open loop](/docs/confirmation-of-funds-y-n-response#3-ceg-checklist-requirement).

### 6 Report a completed funds check

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 34 |

The account provider must return **Yes** or **No** immediately, with a unique response identifier for audit tracing. A timestamp is optional. The response identifier is not the issuer's request reference. See the original response callout for [closed loop](/docs/confirmation-of-funds-y-n-response#2-ceg-checklist-requirement) or [open loop](/docs/confirmation-of-funds-y-n-response#4-ceg-checklist-requirement).

### 7 Explain an unavailable response

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

If the provider cannot respond, availability is unknown. Notify the customer and give the reason rather than reporting insufficient funds. See [customer notifications in the original guidance](/docs/confirmation-of-funds-y-n-response#customer-notifications-and-concurrent-checks).