---
title: 'Combined PIS: Roundel Reference'
excerpt: >-
  Compare the combined Payment Initiation Services journey with the originals
  and their published guidance.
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

These comparison markers describe the simulated screens. They are not the roundel numbering or a substitute for checklist requirements in the published guidelines.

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

A funds check does not reserve funds or guarantee execution. The PISP can stop after a negative result or simulate a separate submission and rejection. The repeat-check path is available only when the bank permits it and authentication is still valid. See [Confirmation of Funds for PISPs](/docs/confirmation-of-funds-pisp).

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