---
title: Re-Authentication of CoF Access at the ASPSP
excerpt: >-
  Trace how a card issuer and account provider restore access for future
  Confirmation of Funds checks.
---
Follow the steps a customer takes to restore Confirmation of Funds (CoF) access after their account provider invalidates the access token.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Re-Authentication of CoF Access at the ASPSP](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/re-authentication-of-cof-access/latest/) |
| Service | CBPII |

Re-authentication is not normally required after the customer gives [initial consent](doc:consent-for-confirmation-of-funds). The account servicing payment service provider (ASPSP), such as a bank, may invalidate the access token, for example if it suspects fraud. Successful re-authentication establishes a new token for future checks. It does not itself run a [funds check](doc:confirmation-of-funds-y-n-response).

1. The card-based payment instrument issuer (CBPII) explains why access needs to be restored and shows the original account and consent details.
2. The account provider applies strong customer authentication (SCA). The customer reviews the requesting issuer, account and consent details, then chooses whether to proceed.
3. The customer returns to the issuer. The issuer confirms restoration only if the customer completed the flow successfully.

[Try the interactive journey](doc:interactive-re-authentication-of-cof-access) or [review the screen markers](doc:review-re-authentication-of-cof-access).

## CEG Checklist Requirements & CX Considerations

The heading numbers are the published screen markers. Checklist reference IDs are separate.

### 1. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Alert the customer that they need to re-authenticate to restore funds-check access.

### 2. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain that the customer must authenticate with their account provider to restore access, and why the step is needed.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

Give the customer enough information to make an informed consent decision. Explain that a later check returns yes or no for a specific amount. The issuer must not store that answer or use it for another transaction.

### 4. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8, 32 |

Ask for consent clearly. Show the original account identifier and/or provider and the account name if originally supplied. Mask the original account identifier on the issuer’s consent screen. Show whether consent is ongoing or has an expiry date. The issuer may change the expiry date; the simulator keeps it unchanged.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Follow the redirection guidance when sending the customer to their account provider.

### 6. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 1 |

Apply SCA with no more steps than the account provider uses in its direct channel.

### 7. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain that authentication lets the customer continue restoring access for funds checks.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 31 |

The account provider must obtain explicit consent before the first request from each issuer. On the re-authentication review screen, show the requesting issuer, the account name and identifier, and the expiry or ongoing status.

### 9. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain that a check does not share the balance or reserve funds. Explain how to revoke permission and where to view request history if available.

### 10. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Show **Proceed** and **Cancel** with equal prominence on the same screen as the information in items 8 and 9.

### 11. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Follow the redirection guidance when returning the customer to the issuer.

### 12. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Confirm that access for future funds checks has been restored. Do not imply that a check has already run.