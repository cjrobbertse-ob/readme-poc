---
title: Scheduled Payments – Future Dated
excerpt: >-
  Follow the one-off future-dated payment journey and trace the published CEG
  requirements.
---
Follow a one-off UK domestic payment from choosing a future execution date to receiving scheduling confirmation from the payment initiation service provider (PISP).

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Scheduled Payments – Future Dated](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-scheduled-payments/latest/) |
| Checklist | [CEG Checklist Reference](https://standards.openbanking.org.uk/wp-content/uploads/2024/06/Customer-Experience-Guidelines-Checklist-Version-v4.0-Final.xlsx) |
| Interactive journey | [Open the interactive journey](/docs/interactive-single-domestic-scheduled-payments) |

## User journey

1. At the PISP, the customer reviews the amount, payee, account and expected execution date, then gives consent. The published example selects the account at the PISP. For bank-side account selection, see [Account Selection at ASPSP](/docs/single-domestic-payments-acc-selection-aspsp).
2. The account servicing payment service provider (ASPSP, typically the customer’s bank) authenticates the customer. If the bank will use a different execution date, it explains the difference before the customer proceeds.
3. The customer returns to the PISP, which shows the scheduling information returned by the bank. A payment can be scheduled without having been executed or settled.
4. To change or cancel a scheduled payment, the customer goes to their bank. The standard does not support these actions through the PISP. A bank may offer them in its own online channel.

## Wireframes

Compare the [published wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.4-FDP-Supp-Info.png) with the [interactive journey](/docs/interactive-single-domestic-scheduled-payments). The image includes standing-order fields and places markers 2 and 3 in the opposite order from the written guidance. The simulator follows the written guidance: item 2 is account selection and item 3 is date selection. It shows one payment, with no recurring schedule.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

The PISP must let the customer supply the minimum payment details or prefill them, including the amount and currency, payee account name, and payee account identification.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

Let the customer identify the account to debit or select the bank where they will choose that account.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 21 |

The PISP must let the customer choose the expected execution date or prefill and display it.

### 4. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

Request explicit consent. Show the expected execution date, amount and currency, payee account name, any supplied payment reference, and the payer account and/or selected bank. Show any payee account identification the customer entered so they can verify it.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer on the consent screen that they will be sent to their bank to complete the payment setup.

### 6. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Make it clear that the customer is moving from the PISP to their bank.

### 7. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 19, 1 |

Where required, the bank applies strong customer authentication (SCA), including dynamic linking to the amount and payee. Authentication must not take more steps than in the bank’s direct channel. Supplementary information may require a review step; it is not a second request for consent.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 20, 28 |

The bank must display the payment details and explain any difference between the expected execution date and the date it will use.

### 9. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Where the bank presents supplementary information and offers a **Proceed** action, it should explain that choosing **Proceed** commits the future-dated payment. It does not execute it immediately.

### 10. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Make the return to the PISP clear. Item 10 points to journey item 9 in [Account Selection at PISP](/docs/single-domestic-payments-acc-selection-pisp), not to a separate checklist reference 9.

### 11. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

The PISP must display the information it receives from the bank, including expected execution and settlement timing if supplied. Do not describe a scheduled payment as executed.

### 12. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required | — |

The PISP must direct customers to their bank to amend or cancel a scheduled payment where the bank supports it. The PISP cannot do either through this standard.

### 13. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 27 |

The PISP should follow up with the bank and give the customer the latest available execution status.

## Published item 8a: Payment limits

Checklist reference **28f** requires the bank to match the minimum and maximum limits offered for the payment type in its direct online channels. Item 8a has no numbered marker in the published image.