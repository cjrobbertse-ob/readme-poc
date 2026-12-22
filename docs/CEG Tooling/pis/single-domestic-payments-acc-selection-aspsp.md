---
title: Account Selection at ASPSP
excerpt: >-
  Follow the bank-side account selection journey and trace its published CEG
  requirements.
hidden: false
---
Follow a single UK domestic payment from consent at the payment initiation service provider (PISP) to account selection and payment submission at the customer’s bank.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Account Selection at ASPSP](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-aspsp/latest/) |
| Checklist | [CEG Checklist Reference](https://standards.openbanking.org.uk/wp-content/uploads/2024/06/Customer-Experience-Guidelines-Checklist-Version-v4.0-Final.xlsx) |
| Interactive journey | [Open the interactive journey](/docs/interactive-single-domestic-payments-acc-selection-aspsp) |

## User journey

1. The customer selects their account servicing payment service provider (ASPSP, typically their bank), reviews the payment details, and gives consent at the PISP. They do not select the account to debit yet.
2. The PISP redirects the customer to the ASPSP. The ASPSP authenticates the customer unless an exemption applies.
3. The customer selects the account to debit, reviews the payment details, and proceeds to submit the payment at the ASPSP. This action is not another request for consent. Open Banking Ltd’s position is that selecting an account, adding missing information, or seeing a balance does not itself call for a second strong customer authentication. Each ASPSP determines how to apply that guidance.
4. The ASPSP returns the customer to the PISP, which shows the status it received. Initiation does not confirm settlement.

## Wireframes

Compare the [published wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.3.-Single-Domestic-Payments-Acc-Selection-ASPSP-2.png) with the [interactive journey](/docs/interactive-single-domestic-payments-acc-selection-aspsp). The numbered markers (roundels) are separate from the checklist references below. See the published source for the full wording.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

The PISP **must** let the customer enter, or prefill, the minimum payment details, including amount and currency, payee account name, and payee account identification.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

In this journey, the PISP lets the customer identify their ASPSP without choosing the specific account to debit. The customer makes that choice at the ASPSP.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

Before redirecting, the PISP **must** obtain clear consent and show the amount and currency, payee account name, selected ASPSP, and any payment reference already supplied. It **must** show payee account identifiers entered by the customer. Showing prefilled identifiers is optional.

### 4. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer on the consent screen that they will be transferred to the ASPSP.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain the outbound handoff so the customer knows where they are going and why.

### 6. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 19, 1 |

The ASPSP **must** apply strong customer authentication (SCA) with dynamic linking unless an exemption applies. Authentication **must not** take more steps than in the ASPSP’s direct channel.

### 7. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Optional | — |

The ASPSP may explain that the customer is authenticating to continue the payment. Authentication is not itself the submission action in this example.

### 8. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

The ASPSP should let the customer review the amount and currency, payee name and account identifiers, any supplied reference, and the selected payer account before submitting the payment.

### 9. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 23 |

The ASPSP **must** let the customer select the account to debit when the PISP did not send a selected payer account.

### 10. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain that selecting **Proceed** makes the payment. Do not describe it as giving consent again.

### 11. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Make clear that the customer is returning to the PISP.

### 12. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

The ASPSP provides initiation and execution information. The PISP **must** show the information it receives, such as the payment ID and reported status. Do not present initiation as settlement.

### 13. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 27 |

The PISP **should** follow up for the latest available execution status and communicate it to the customer separately from initial confirmation.

## Published item 9a: Payment limits

Checklist reference **28f** requires the ASPSP to match the minimum and maximum limits offered for the payment type in its direct online channels. Item 9a has no roundel in the published wireframe.