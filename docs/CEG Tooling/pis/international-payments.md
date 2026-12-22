---
title: International Payments
excerpt: >-
  Follow a SEPA payment and trace exchange-rate disclosures, consent, bank
  review and confirmation to the published CEG.
table_of_contents: false
---
Follow a single euro SEPA (Single Euro Payments Area) transfer from payment details and consent to the bank’s exchange-rate review and payment confirmation.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [International Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/international-payments/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |
| Interactive journey | [Open the interactive journey](/docs/interactive-international-payments) |

## User journey

1. At the payment initiation service provider (PISP), the customer reviews the amount and currency, destination, priority, payee, and funding account, then gives explicit consent. The account servicing payment service provider (ASPSP, typically the bank) determines which currencies, destinations, and routing options it supports through its direct online channel.
2. At the bank, the customer authenticates and supplies any missing information the bank needs. The bank displays the exchange rate, charges, and total debit. The customer can **Proceed** or **Cancel** from the same review screen.
3. The PISP displays the confirmation returned by the bank, including the actual exchange rate used if the bank supplies it. Initial confirmation and the latest execution status are separate.

## Optional: Future-dated payments and standing orders

- **Future-dated payment:** If offered, let the customer choose a requested execution date or prefill it. Include the date on the consent screen and in the payment order sent to the bank. Direct the customer to the bank’s own online channel to amend or cancel, where supported. The PISP cannot do either under this standard. Where the bank supports cancellation in its direct online channel, the customer must be able to cancel through the business day before execution.
- **International standing order:** Use the international payment journey and include the recurring schedule in the payment order. Follow [Standing Orders item 2](/docs/standing-orders) for the first payment, frequency, differing recurring details, and the final payment details or payment count for a fixed-term order.

## Wireframes

Compare the [published wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.6.-International-Payments.png) with the [simulator’s screen definitions](/docs/international-payments-wireframes). The simulator models an immediate SEPA payment from a GBP account; the guideline also covers eligible foreign-currency accounts. Item 3 applies to future-dated payments and is documented here rather than simulated.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

Let the customer enter, or prefill, the amount, currency, destination, priority, payee name, and payee account identifier. Capture any additional information the bank requires. A payment reference is recommended.

### 2. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

If you show a foreign exchange (FX) rate at the PISP, distinguish an indicative estimate from an actual rate if available.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 21 |

For a future-dated payment, let the customer choose the requested execution date or prefill it. Show the date at consent and send it in the payment order.

### 4. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

Let the customer identify the funding account or select the bank where they will choose it. See item 2 in [Account Selection at PISP](/docs/single-domestic-payments-acc-selection-pisp).

### 5. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

Show the payment summary and obtain explicit consent. Include any payee account details the customer entered so they can verify them.

### 6. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain on the consent screen that the customer will be sent to their bank.

### 7. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard redirect screen and message for the handoff from the PISP to the bank.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 19, 1 |

Apply strong customer authentication (SCA) where required, including dynamic linking as described in item 8 of [Account Selection at PISP](/docs/single-domestic-payments-acc-selection-pisp).

### 9. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 20, 23 |

At the bank, show supplementary information and let the customer complete any missing payment details during the authentication journey.

### 10. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Show the FX rate. Label an indicative rate as an estimate; for a firm quote, show how long the rate is valid.

### 11. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Disclose the international payment charges in line with the customer’s account contract.

### 12. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Show the total debit, including charges, and make clear if it depends on an indicative rate. Show the expected value date if you have it.

### 13. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain that choosing **Proceed** commits the customer to the payment.

### 14. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Show the information in items 9–12 on the bank’s review screen with equally prominent **Proceed** and **Cancel** actions.

### 15. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard screen and message for the return from the bank to the PISP. See domestic journey item 9.

### 16. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Show the confirmation information the bank supplied. If it includes the actual FX rate used, the PISP must show that rate. See domestic journey item 10.

### 17. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Optional | — |

With the customer’s consent, the PISP may save account details the customer entered for future transactions within the payment initiation service they explicitly requested. See domestic journey item 11.

### 18. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 27 |

Check with the bank and provide the latest available execution status. See domestic journey item 12.

## Published item 9a: Payment limits

Checklist reference **28f** requires the bank to match the minimum and maximum payment limits for this payment type in its direct online channels. Item 9a has no separate roundel in the published wireframe.