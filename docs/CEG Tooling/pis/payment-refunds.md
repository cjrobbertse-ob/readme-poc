---
title: Payment Refunds
excerpt: >-
  Collect refund routing details with explicit consent and distinguish checkout
  confirmation from issuing a refund.
---
Collect account details with permission at checkout so a later refund can reach the account used for the original payment.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Payment Refunds](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/payment-refunds/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |
| Interactive journey | [Open the interactive journey](/docs/interactive-payment-refunds) |

## Collect refund details at checkout

1. If a refund is realistically possible, ask for explicit permission to obtain the debit account details for refunds. Ask in the same step as payment consent, but make the two decisions distinct. If a refund is not realistically possible, do not ask for the details.
2. If the customer grants permission, send the refund consent indicator with the payment initiation request. The account servicing payment service provider (ASPSP, typically the bank) returns the details of the account actually debited in its payment initiation response. For a UK domestic payment, these can be a sort code and account number.
3. On return, confirm receipt if the payment initiation service provider (PISP) received the details. Store them securely and only for as long as needed for the stated refund purpose. Do not imply a refund has been requested or sent.

## Issue and reconcile a later refund

A refund is a **new payment** to the original debit account, not a reversal. The guideline standardises how the account details are obtained; it does not prescribe how the merchant and PISP arrange to send the refund.

1. Use the original debit account as the destination when issuing a refund.
2. Use the original payment reference. Add `REF` or `REFUND` only if the full reference, including any separator, fits within 18 characters. If it does not fit, keep the original reference without truncating it.
3. Reconcile multiple partial refunds against the original payment. The merchant is responsible for this reconciliation.

## Wireframes

Compare the [published wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/3Z-4.1.12-Payment-Refunds.png) with the [simulator’s screen definitions](/docs/payment-refunds-wireframes). The simulator uses the linked [Account Selection at ASPSP](/docs/single-domestic-payments-acc-selection-aspsp) pattern for bank authentication and debit account selection, then stops at checkout confirmation. No refund is issued in the simulation.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8a |

Obtain explicit permission before requesting account details for refunds. Explain that the PISP may use the details or share them with the payee if the customer requests a refund. Ask in the same step as payment consent, but do not treat payment consent as permission to request refund details.

### 2. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use clear language to explain which routing details the bank will share and why they are needed for a refund.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 8a |

When refund consent is indicated, the bank must return the debit account details in the payment initiation response. Return enough information to route a refund to the account actually debited. The published Payment Refunds page prints reference 8a for both items 1 and 3.

### 4. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Confirm receipt of refund details. Keep them secure, retain them only as long as needed, and limit their use to the refund purpose unless you clearly communicate another use and consider the appropriate lawful basis.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Consider showing what data you collected, why, how long you keep it, how you protect it, and how quickly refunds may be processed. These suggested disclosures do not replace the required privacy notice.