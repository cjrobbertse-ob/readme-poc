---
title: Confirmation of Funds Yes / No Response
excerpt: >-
  Trace background CBPII funds checks in closed-loop and open-loop networks
  against the published CEG.
---
Trace a Confirmation of Funds (CoF) check from a card transaction to the account provider’s response.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Confirmation of Funds Yes / No Response](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/confirmation-of-funds-y-n-response/latest/) |
| Service | CBPII |

Before running a check, obtain the permissions described in [Consent for Confirmation of Funds](doc:consent-for-confirmation-of-funds). The card-based payment instrument issuer (CBPII) asks the account servicing payment service provider (ASPSP) whether the funding account covers the amount. This happens in the background once the customer initiates a transaction with the issued instrument. It requires no further customer interaction for the check itself.

1. Wait for the customer to initiate the card transaction. Do not use CoF as a general balance check.
2. Send the existing consent ID, the transaction amount and currency, and a unique issuer-assigned request reference. Link the reference to the transaction ID so you can trace it later.
3. Return **Yes** or **No** immediately, without materially delaying the transaction. Include a response ID unique within the account provider’s systems. You may also include a timestamp.

| Outcome | Meaning |
| --- | --- |
| Yes | Funds cover the requested amount at the time of the check. This does not reserve funds or confirm that the payment succeeded. |
| No | Funds do not cover the requested amount at the time of the check. |
| Unable to respond | The check did not establish availability. This is not a third funds response or a synonym for **No**. |

[Try the interactive journey](doc:interactive-confirmation-of-funds-y-n-response) or [review the published callouts](doc:review-confirmation-of-funds-y-n-response).

## CEG Checklist Requirements & CX Considerations

The numbers below are CoF callouts, not the numbered steps in the full network transaction diagrams.

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 33 |

**Closed loop:** The issuer must send a check only after the payer initiates a transaction for that amount with the issued instrument. Include the existing consent ID, amount and currency, and unique issuer-assigned request reference. The reference should relate to the transaction ID.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 34 |

**Closed loop:** The account provider must return **Yes** or **No** immediately, with a unique response ID for audit tracing. A timestamp is optional. The response ID is not the issuer’s request reference.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 33 |

**Open loop:** Apply the same request trigger, consent and request data rules as in callout 1.

### 4. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 34 |

**Open loop:** Apply the same immediate yes/no response and audit ID rules as in callout 2.

## Customer notifications and concurrent checks

The account provider should notify the customer when the answer is **No** and should notify them with the reason if it cannot respond. Customers can ask to turn off negative-response alerts. The issuer may also notify the customer of a **No**, and the account provider may notify the customer of every check. These notifications are not mandatory response fields.

With the relevant consents, issuers should support simultaneous checks for different transactions and across accounts. Account providers should handle simultaneous checks from the same or different issuers, including checks for the same funding account.