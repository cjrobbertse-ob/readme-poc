---
title: Standing Orders
excerpt: >-
  Follow domestic standing-order setup and trace each step to the published Open
  Banking customer experience guidance.
---
Follow a UK domestic standing order from choosing a recurring schedule to checking that the bank accepted the setup.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Standing Orders](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/standing-orders/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |
| Interactive journey | [Open the interactive journey](/docs/interactive-standing-orders) |

## User journey

1. At the payment initiation service provider (PISP), the customer reviews the payee, funding account, and recurring schedule, then gives consent. The published wireframe shows account selection at the PISP. If the customer selects the funding account at the bank instead, use [Account Selection at ASPSP](/docs/single-domestic-payments-acc-selection-aspsp) alongside this checklist.
2. The account servicing payment service provider (ASPSP, typically the customer’s bank) authenticates the customer and displays the payment details and schedule. It identifies any execution date that differs from the scheduled date.
3. The customer returns to the PISP, which displays the information the bank returned. Successful setup does not mean that any individual payment has executed or settled.
4. To amend or cancel an existing standing order, the customer goes to their bank’s own channel where supported. The PISP can set up the order but cannot amend or cancel it.

## Wireframes

Compare the [published standing-order wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.4-FDP-Supp-Info.png) with the [simulator’s screen definitions](/docs/standing-orders-wireframes). The simulator includes fixed-term and ongoing orders and an illustrative execution-date difference. For additional frequency examples, see [PIS Parameters and Considerations](https://standards.openbanking.org.uk/customer-experience-guidelines/appendices/pis-parameters-and-considerations/latest/).

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

Let the customer enter the payee’s name and account identification, or prefill them. Capture any supplementary information the bank requires. Providing a payment reference is best practice.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 21 |

Let the customer select the schedule or prefill and display it. Include the first payment date, amount and currency (GBP for UK domestic payments), frequency, and any differing recurring payment details. For a fixed-term standing order, include final payment details or the number of payments.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

Let the customer identify the paying account or select the bank where they will choose it. See item 2 in [Account Selection at PISP](/docs/single-domestic-payments-acc-selection-pisp).

### 4. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

Request explicit consent for the standing order. Show the schedule and frequency, payee name, supplied reference and supplementary information, and the funding account and/or bank. Show any payee account identifier the customer entered so they can verify it. The guidance recommends masking funding account details selected from a list, but not details the customer typed.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer on the consent screen that they will go to their bank to complete setup.

### 6. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Make the handoff from the PISP to the bank clear with the standard redirect screen and message.

### 7. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 19, 1 |

Apply strong customer authentication (SCA) where required, including dynamic linking as described in the referenced single domestic payment guidance. Authentication must not take more steps than in the bank’s direct channel. Do not add steps beyond authentication unless supplementary information is needed.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 20, 28 |

Display the payment details and recurring schedule. For each affected payment, show any difference between the scheduled and actual execution day. The guidance does not prescribe a universal rule for moving payments to another date.

### 9. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

When presenting supplementary information and a **Proceed** action, explain that choosing **Proceed** commits the customer to setting up the standing order.

### 10. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Make the return from the bank to the PISP clear with the standard return screen and message. See item 9 in [Account Selection at PISP](/docs/single-domestic-payments-acc-selection-pisp).

### 11. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Display the confirmation information returned by the bank, including expected execution or settlement dates and times, and applicable charges if supplied. Do not present setup confirmation as proof that a payment executed.

### 12. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required | — |

Tell the customer to amend or cancel the standing order through their bank, using its direct online channel where supported. These actions are not available through the PISP under this standard.

### 13. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 27 |

Follow up with the bank and give the customer the latest available execution status.

## Published item 8a: Payment limits

Checklist reference **28f** requires the bank to apply the same minimum and maximum limits for this payment type as in its direct online channels. Item 8a has no separate roundel in the published wireframe.