---
title: Confirmation of Funds for PISPs
excerpt: >-
  Follow a funds check after bank authentication and distinguish funds
  availability from payment initiation and execution.
---
Follow a payment from a funds check after bank authentication to a separate confirmation of whether initiation succeeded.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Confirmation of Funds for PISPs](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/confirmation-of-funds-pisp/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |
| Interactive journey | [Open the interactive journey](/docs/interactive-confirmation-of-funds-pisp) |

## User journey

1. Review the payment details and give consent at the payment initiation service provider (PISP). The PISP stages the payment with the account servicing payment service provider (ASPSP, typically your bank).
2. Authenticate at the bank and return to the PISP. The PISP can then request confirmation of funds for that specific payment.
3. Check the outcome. **Yes** means funds were available at the time of the check, not that the payment has executed or that funds will still be available at execution. **No** means insufficient funds at the time of the check, not necessarily that the PISP will stop. The PISP must communicate whether initiation succeeded separately from the funds check.

## Eligible payments

| Payment type | Eligibility |
| --- | --- |
| Single immediate domestic payment | In scope, including delayed booking if execution is no later than the next working day. |
| Single immediate international payment | In scope when the account is debited immediately. |
| Single future-dated international payment | In scope when the account is debited immediately. |
| Bulk or batch payments | Out of scope. |

## Process flow and wireframes

Compare the **Process Flow** in the [published guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/confirmation-of-funds-pisp/latest/) with the [simulator’s screen definitions](/docs/confirmation-of-funds-pisp-wireframes). The numbered markers represent process steps, including exchanges between providers. The simulator exposes those steps for learning; they are not all customer-facing screens required by the guideline.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

Collect the minimum payment details and obtain the customer’s consent before staging the payment with the bank. See items 1 and 3 of [Account Selection at PISP](/docs/single-domestic-payments-acc-selection-pisp).

### 2. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard redirect screen and message when sending the customer to their bank.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 19, 1 |

Apply strong customer authentication (SCA), including dynamic linking, unless an exemption applies. If the bank needs supplementary information, follow the supplementary-information journey referenced in the published guidance.

### 4. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard return screen and message to send the customer from the bank back to the PISP.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required | — |

The PISP must be able to request confirmation of funds after the bank authenticates the customer.

### 6. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 29a, 29b |

If the bank can answer directly, it must immediately return **Yes** or **No**, using the same factors it uses in its direct channel, such as balance, agreed overdraft and fees. It must still return **No** for insufficient funds even if it allows the payment to be initiated.

### 7. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 29a, 29b |

If the bank cannot adequately answer directly, it must provide the PISP with enough information to determine whether funds are available. This is an alternative to the direct response in item 6, not an extra step after it.

### 8. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Optional | — |

On **Yes**, the PISP can submit the payment for execution. Report the resulting initiation status separately from the funds check.

### 9. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

On **No**, tell the customer there are insufficient funds. The PISP may still submit the payment or stop, but it must tell the customer whether initiation succeeded. The PISP may repeat the check only if the bank permits it and the authorisation is still valid.