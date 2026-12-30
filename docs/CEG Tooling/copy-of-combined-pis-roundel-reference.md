---
title: 'Copy of Combined PIS: Roundel Reference'
excerpt: >-
  Compare the combined Payment Initiation Services journey with the originals
  and their published guidance.
deprecated: false
hidden: true
metadata:
  robots: index
---
Compare nine Payment Initiation Services (PIS) journeys in one simulator while keeping the original journeys available for side-by-side review.

1. Open the [combined interactive journey](/docs/interactive-combined-pis) and select a variant and its options.
2. Open the matching original below to compare the screens and status. Use the published Customer Experience Guidelines (CEG) for the requirements that apply to your implementation.
3. Use the [validation guide](/docs/validate-combined-pis) to check each path. Open the [review page](/docs/review-combined-pis) to inspect the routes or the [wireframes](/docs/combined-pis-wireframes) to see how they are defined.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published source | [Payment Initiation Services guidelines](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |

## Source journeys

| Variant | Original simulator | Published guidance |
| --- | --- | --- |
| Account Selection at PISP (payment initiation service provider) | [Original PISP journey](/docs/interactive-single-domestic-payments-acc-selection-pisp) | [Account Selection at PISP](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/); [Supplementary information](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-supplementary-information/latest/) |
| Account Selection at ASPSP (account servicing payment service provider, referred to here as the bank) | [Original ASPSP journey](/docs/interactive-single-domestic-payments-acc-selection-aspsp) | [Account Selection at ASPSP](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-aspsp/latest/) |
| Scheduled Payments | [Original scheduled payments journey](/docs/interactive-single-domestic-scheduled-payments) | [Single Domestic Scheduled Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-scheduled-payments/latest/) |
| Standing Orders | [Original standing orders journey](/docs/interactive-standing-orders) | [Standing Orders](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/standing-orders/latest/) |
| International Payments | [Original international payments journey](/docs/interactive-international-payments) | [International Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/international-payments/latest/) |
| Bulk or Batch Payments | [Original bulk and batch journey](/docs/interactive-bulk-batch-payments) | [Bulk / Batch Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/bulk-batch-payments/latest/) |
| Multi-authorisation Payments | [Original multi-authorisation journey](/docs/interactive-multi-authorisation-payments) | [Multi-authorisation Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/multi-authorisation-payments/latest/) |
| Confirmation of Funds for PISPs | [Original funds-check journey](/docs/interactive-confirmation-of-funds-pisp) | [Confirmation of Funds for PISPs](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/confirmation-of-funds-pisp/latest/) |
| Payment Refunds | [Original refunds journey](/docs/interactive-payment-refunds) | [Payment Refunds](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/payment-refunds/latest/) |

## CEG Checklist Requirements & CX Considerations

Combined PIS uses its own roundel numbers because the same number can refer to different guidance in different source journeys. Each roundel describes an equivalent step in the combined simulator and links to the relevant source guidance. The combined numbers are not checklist references or a substitute for the published guidelines.

### 1 Review supplementary information

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 20 |

When supplementary information is needed, the bank must show at least the amount, currency and payee account name. Put **Proceed** and **Cancel** on the same screen with equal prominence. The overdraft warning is not a second consent request. See [PISP guidance item 107](/docs/single-domestic-payments-acc-selection-pisp#107-ceg-checklist-requirement), which corresponds to published supplementary roundel 7.

### 2 Review changes to dates

| Type | Classification |
| --- | --- |
| CX Consideration | Conditional |

Show which date changed before the customer decides. For a standing order, distinguish the changed instalment from the rest of the schedule. Report scheduling or setup separately from execution. Compare the [scheduled payment](/docs/single-domestic-scheduled-payments) and [standing order](/docs/standing-orders) guidance.

### 3 Distinguish the indicative rate from the firm quote

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

Show the rate, fee and total together. Mark the indicative total as an estimate and identify the firm quote and its sample validity. Show the final sample rate and debit after initiation. See [International Payments](/docs/international-payments) for the separate published callouts on quoting and confirmation.

### 4 Make missing details and extra approvals visible

| Type | Classification |
| --- | --- |
| CX Consideration | Conditional |

Show which details the bank needs to complete an instruction. Keep bulk shared details separate from batch per-payment details. For multi-authorisation, show pending approval separately from receipt of all approvals; neither status confirms settlement. See the [bulk and batch](/docs/bulk-batch-payments) and [multi-authorisation](/docs/multi-authorisation-payments) guidance.

### 5 Keep the funds check separate from submission

| Type | Classification |
| --- | --- |
| CX Consideration | Conditional |

A funds check does not reserve funds or guarantee execution. The PISP can request the check after bank authentication. It can stop after a negative result or simulate a separate submission and rejection. The repeat-check path is available only when the bank permits it and authentication is still valid. See [funds-check item 5](/docs/confirmation-of-funds-pisp#5-cx-consideration) for the request and [item 9](/docs/confirmation-of-funds-pisp#9-cx-consideration) for a negative result.

### 6 Ask for refund permission separately

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 8a |

If a refund is realistically possible, ask for explicit permission to obtain routing details without making that permission a condition of payment. Do not request the details when a refund is not realistically possible. See item 1 in [Payment Refunds](/docs/payment-refunds).

### 7 Confirm receipt of refund details

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

Tell the customer whether the provider received the routing details. Sharing routing details is not issuing a refund. See item 4 in [Payment Refunds](/docs/payment-refunds).

### 8. Review and give consent for a domestic payment

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

Request clear consent at the PISP before sending the customer to the bank. Show the amount and currency, payee name, payer account or selected bank as applicable, and any supplied payment reference. See [PISP item 3](/docs/single-domestic-payments-acc-selection-pisp#3-ceg-checklist-requirement) and [ASPSP item 3](/docs/single-domestic-payments-acc-selection-aspsp#3-ceg-checklist-requirement).

### 9. Show the handoff to the bank

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

Make clear that the customer is leaving the PISP and going to the bank to authenticate. See [PISP item 5](/docs/single-domestic-payments-acc-selection-pisp#5-cx-consideration) and [ASPSP item 5](/docs/single-domestic-payments-acc-selection-aspsp#5-cx-consideration).

### 10. Authenticate a payment with the account selected at the PISP

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19, 1 |

When strong customer authentication (SCA) applies, link it to the amount and payee. For a complete order, do not add a separate confirmation step unless supplementary information is required. See [PISP item 8](/docs/single-domestic-payments-acc-selection-pisp#8-ceg-checklist-requirement).

### 11. Show the return to the PISP

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

Make clear that the customer is returning from the bank to the PISP. See [PISP item 9](/docs/single-domestic-payments-acc-selection-pisp#9-cx-consideration) and [ASPSP item 11](/docs/single-domestic-payments-acc-selection-aspsp#11-cx-consideration).

### 12. Report the domestic payment status

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Show the initiation and execution information the PISP receives from the bank. Do not present initiation as settlement. See [PISP item 10](/docs/single-domestic-payments-acc-selection-pisp#10-ceg-checklist-requirement) and [ASPSP item 12](/docs/single-domestic-payments-acc-selection-aspsp#12-ceg-checklist-requirement).

### 13. Obtain consent before staging a funds-check payment

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

Collect the minimum payment details and obtain consent before staging the payment at the bank. Staging does not submit the payment. See [funds-check item 1](/docs/confirmation-of-funds-pisp#1-ceg-checklist-requirement).

### 14. Send the customer to the bank for the staged payment

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

Use the standard redirect screen and message to send the customer to their bank. See [funds-check item 2](/docs/confirmation-of-funds-pisp#2-cx-consideration).

### 15. Authenticate the staged payment

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 19, 1 |

Apply SCA, including dynamic linking, unless an exemption applies. Follow the supplementary-information guidance if the bank needs more information. See [funds-check item 3](/docs/confirmation-of-funds-pisp#3-ceg-checklist-requirement).

### 16. Return to the PISP before checking funds

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

Use the standard return screen and message to send the customer back to the PISP. See [funds-check item 4](/docs/confirmation-of-funds-pisp#4-cx-consideration).

### 17. Choose the debit account at the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 23 |

Let the customer choose the account to debit if the PISP did not send a selected payer account. See [ASPSP item 9](/docs/single-domestic-payments-acc-selection-aspsp#9-ceg-checklist-requirement).

### 18. Show the requested date or schedule

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 21 |

Let the customer choose the expected execution date for a scheduled payment or the schedule for a standing order, or prefill and display it. For a fixed-term standing order, include the final payment details or number of payments. See [scheduled payment item 3](/docs/single-domestic-scheduled-payments#3-ceg-checklist-requirement) and [standing order item 2](/docs/standing-orders#2-ceg-checklist-requirement).

### 19. Distinguish a direct Yes or No from initiation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 29a, 29b |

If the bank can answer directly, it must return **Yes** or **No** based on the same factors it uses in its direct channel. It must still return **No** for insufficient funds even if it allows initiation. See [funds-check item 6](/docs/confirmation-of-funds-pisp#6-ceg-checklist-requirement).

### 20. Determine funds availability from bank data

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 29a, 29b |

If the bank cannot adequately answer **Yes** or **No** directly, it must provide enough information for the PISP to determine availability. This replaces the direct response; it is not an extra step after it. See [funds-check item 7](/docs/confirmation-of-funds-pisp#7-ceg-checklist-requirement).

### 21. Report scheduling or setup separately from execution

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Display the confirmation information returned by the bank, including expected execution or settlement timing if supplied. Scheduling a payment or setting up a standing order does not mean a payment has executed. See [scheduled payment item 11](/docs/single-domestic-scheduled-payments#11-ceg-checklist-requirement) and [standing order item 11](/docs/standing-orders#11-ceg-checklist-requirement).