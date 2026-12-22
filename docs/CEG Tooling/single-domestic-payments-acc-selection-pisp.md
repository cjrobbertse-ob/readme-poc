---
title: Account Selection at PISP
excerpt: >-
  Trace the single domestic payment journey and its published CEG checklist
  references.
---
Follow a single immediate domestic payment from account selection at the payment initiation service provider (PISP) to authentication at the account provider and confirmation back at the PISP.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Account Selection at PISP](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/) |
| Checklist | [CEG Checklist Reference](https://standards.openbanking.org.uk/wp-content/uploads/2024/06/Customer-Experience-Guidelines-Checklist-Version-v4.0-Final.xlsx) |
| Interactive journey | [Open the interactive journey](/docs/interactive-single-domestic-payments-acc-selection-pisp) |

## User journey

1. At the PISP, the customer supplies or chooses the account to pay from, reviews the payment details and gives consent. The PISP may also offer an account-provider selection path where the customer chooses the account later.
2. The PISP redirects the customer to their account servicing payment service provider (ASPSP, typically their bank) to authenticate. When the ASPSP receives a complete payment order and no supplementary information is needed, it returns the customer to the PISP without a separate confirmation step.
3. The PISP shows the status it received and follows up for execution updates. Payment initiation does not mean the payment has settled.

## Wireframes

Compare the [published wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.1.-Single-Domestic-Payments-Acc-Selection-PISP-3.png) with the [interactive journey](/docs/interactive-single-domestic-payments-acc-selection-pisp). The numbered markers (roundels) are separate from the checklist references. The summaries below distinguish requirements from recommendations; see the published source for the full wording.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

The PISP **must** let the customer enter, or prefill, the amount and currency (GBP for UK implementations), payee account name and identification, and any supplementary information the ASPSP publishes as required. A payment reference is optional but good practice.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

The PISP **must** offer at least one way for the customer to identify the account to pay from: enter account details, choose a saved account, or identify the ASPSP and select the account there later.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

The PISP **must** request clear, specific payment consent and show the amount and currency, payee name, and payer account identification and/or selected ASPSP. Show any entered or prefilled payment reference or supplementary information. The PISP **must** show payee account identification if the customer entered it; displaying it is optional when the PISP prefilled it.

### 4. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer on the consent screen that they’ll be transferred to their ASPSP to authenticate the payment.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Make the handoff from the PISP to the ASPSP clear so the customer knows where they’re going and why.

### 6. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 28 |

Unless a strong customer authentication (SCA) exemption applies, the ASPSP **must** show the amount, currency and payee name on the authentication or return screen.

### 7. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Make it clear to the customer that authenticating at their ASPSP will make the payment. Do not present authentication as a separate consent request.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19, 1 |

When SCA applies, authentication, including dynamic linking to the amount and payee, **must** be the only action the ASPSP requires for a complete payment order, unless supplementary information is required. Authentication **must not** take more steps than in the ASPSP’s direct channel.

### 9. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Make the return to the PISP clear. Where the ASPSP has a complete order and needs no supplementary information, it **must** return the customer after authentication without an extra confirmation step.

### 10. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

The ASPSP provides initiation and execution information (25). The PISP **must** display the information it receives (26), such as the payment ID and timestamped status, and expected execution and settlement times or charges if supplied.

### 11. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Optional | — |

The PISP may save customer-provided payer account details with the customer’s consent for future payments or refunds where this is part of the service the customer explicitly requested.

### 12. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 27 |

The PISP **should** follow up with the ASPSP and give the customer the latest available execution status. Treat this as separate from initial confirmation.

## Published item 6a: Payment limits

Checklist reference **28f** requires the ASPSP to match the minimum and maximum payment limits in its direct online channels. The published wireframe has no roundel for item 6a.