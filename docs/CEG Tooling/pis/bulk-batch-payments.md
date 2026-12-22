---
title: Bulk / Batch Payments
excerpt: >-
  Follow bulk and batch payments from payment details and consent through bank
  review and initiation status.
---
Follow a bulk or batch payment from reviewing the payment file to checking the initiation status returned by the bank.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Bulk / Batch Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/bulk-batch-payments/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |
| Interactive journey | [Open the interactive journey](/docs/interactive-bulk-batch-payments) |

## User journey

1. At the payment initiation service provider (PISP), review the payment instructions. A **bulk payment** pays multiple recipients from one debit account using the same date, currency and scheme. A **batch payment** uses multiple debit accounts, and the date, currency or scheme can vary by payment.
2. Check the applicable details and give explicit consent. The PISP should not ask you to reselect accounts, schemes or dates already supplied in the file.
3. Authenticate at the account servicing payment service provider (ASPSP, typically your bank). Supply any eligible missing information, review the instructions and choose **Proceed** or **Cancel**. The bank can collect a missing debit account for bulk, not batch.
4. Return to the PISP and check the status reported by the bank. Confirmation that the bank accepted the instructions does not confirm that any payment has settled.

## Wireframes

Compare the [published wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.7.-Bulk-Batch-Payments.png) with the [simulator’s screen definitions](/docs/bulk-batch-payments-wireframes). The simulator uses sample GBP payment files; batch payments can support other combinations in the published guidance.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 21 |

Let the customer enter, or prefill, the total and currency, payment count, and any published supplementary information the bank requires. A file reference is best practice.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 23, 24 |

Do not ask for separate account selection when the file already supplies the debit account details. If they are absent, let the customer enter or select details, or select the bank for bank-side selection where applicable. The bank-side missing-account path applies only to bulk.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 22 |

Do not ask for separate scheme or requested execution date selection when the file already supplies those fields. If a field is missing, let the customer supply it for bulk, or for batch only when it must apply to every payment.

### 4. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

Request explicit consent. Display the applicable total and currency, payment count, file reference, scheme, requested execution date, and debit account or bank. Mask account details previously selected from a list.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer on the consent screen that they will be transferred to their bank.

### 6. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard redirect screen and message from the PISP to the bank.

### 7. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 19, 1 |

Apply strong customer authentication (SCA) where required, following the referenced [Account Selection at PISP](/docs/single-domestic-payments-acc-selection-pisp) guidance.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 20 |

After authentication, the bank must allow customers to complete eligible missing details: the debit account for bulk only, and the scheme or requested date for bulk or when the field applies to every payment in a batch. The bank should also be able to show supplementary information such as the expected execution date, terms or charges.

### 9. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Show the payment instructions the bank received from the PISP.

### 10. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain that choosing **Proceed** commits the customer to the payments.

### 11. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required | — |

Let the customer review the information from items 8–10. Show **Proceed** and **Cancel** on the same screen with equal prominence.

### 12. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard screen and message for the return from the bank to the PISP.

### 13. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Show the initiation status and other confirmation information the bank supplies. Do not imply that acceptance for processing means settlement.

### 14. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 27 |

Follow up with the bank and give the customer the latest available execution status.

## Published item 8a: Payment limits

Checklist reference **28f** requires the bank to apply the same minimum and maximum payment limits for this payment type as in its direct online channels. Item 8a has no separate roundel in the published wireframe.