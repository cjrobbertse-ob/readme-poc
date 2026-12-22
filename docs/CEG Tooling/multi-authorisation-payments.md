---
title: Multi-authorisation Payments
excerpt: >-
  Follow a payment that needs multiple approvals and distinguish approval
  progress from execution.
---
Follow a payment that needs multiple signatories from consent to confirmation that it is awaiting further approvals.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [Multi-authorisation Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/multi-authorisation-payments/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |
| Interactive journey | [Open the interactive journey](/docs/interactive-multi-authorisation-payments) |

## User journey

1. At the payment initiation service provider (PISP), review the payment details and give explicit consent. A complete order includes the debit account. For an incomplete order where the account is missing, follow [Account Selection at ASPSP](/docs/single-domestic-payments-acc-selection-aspsp).
2. Authenticate with the account servicing payment service provider (ASPSP, typically your bank). When the bank shows supplementary information about the approvals, review it and choose **Proceed** or **Cancel**. If the order is complete and the bank does not present supplementary information, the [Account Selection at PISP](/docs/single-domestic-payments-acc-selection-pisp) journey may apply.
3. Return to the PISP and check the authorisation status the bank returned. **Awaiting approvals** means the payment has not executed. Even after all required approvals arrive, rely on the bank’s execution status rather than inferring execution or settlement from the approval count.

## Wireframes

Compare the [published wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.8.-Multi-Authorisation-Payments-2.png) with the [simulator’s screen definitions](/docs/multi-authorisation-payments-wireframes). The follow-up status in the simulator illustrates a later bank response. It does not simulate a second signatory authenticating or approving through the PISP.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

Let the customer supply, or prefill, the minimum payment details, including amount and currency, payee name and account identification.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

Let the customer identify the account to debit or select the bank where they will choose it.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

Show the payment summary and obtain explicit consent at the PISP. Show payee account details the customer entered so they can verify them.

### 4. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer that you will transfer them to their bank.

### 5. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard redirect screen and message for the handoff to the bank.

### 6. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 19, 1 |

Apply strong customer authentication (SCA) where required, including dynamic linking as described in item 8 of Account Selection at PISP.

### 7. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required | — |

After authentication, show any supplementary information needed for the payment, including the requirement for further approvals when applicable.

### 8. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Show the payment instruction details received from the PISP alongside the supplementary information.

### 9. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Show the same multi-authorisation information as in the bank’s direct online channels, which may include the number and names of signatories.

### 10. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain that selecting **Proceed** commits the instruction. It does not bypass further approvals or confirm execution.

### 11. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required | — |

Let the customer **Proceed** or **Cancel** on the same screen as the supplementary information and payment details.

### 12. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard return screen and message from the bank to the PISP. See item 9 of Account Selection at PISP.

### 13. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Show the confirmation and multi-authorisation information returned by the bank. This may include the authorisation status, approvals originally required, approvals received, time of the last status change, and the approval deadline. Do not invent values the bank did not supply.

### 14. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Optional | — |

With the customer’s explicit agreement, the PISP may save account details the customer supplied for future transactions within the requested payment initiation service.

### 15. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Recommended | 27 |

Follow up with the bank and show the latest available execution information, separately from approval progress.

## Published item 6a: Payment limits

Checklist reference **28f** requires the bank to match the minimum and maximum payment limits in its direct online channels. Item 6a has no separate roundel in the published wireframe.