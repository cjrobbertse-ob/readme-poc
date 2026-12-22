---
title: VRP Payments with Delegated SCA
excerpt: >-
  Follow bank-authenticated consent setup and delegated authentication for each
  later VRP payment.
---
Set up variable recurring payment (VRP) consent at the bank, then authenticate a later payment for its specific amount and payee.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [VRP Payments with delegated SCA](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-with-delegated-sca/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/understand-and-download-the-checklist/latest/) |
| Interactive journey | [Open the interactive journey](/docs/interactive-vrp-payments-with-delegated-sca) |

## User journey

1. At the payment initiation service provider (PISP), set or edit the consent limits and duration. Review the recurring authority and authenticate the consent with the account servicing payment service provider (ASPSP, typically your bank).
2. For a later payment, remain in session at the PISP, specify the payee, verify the payment details and complete delegated strong customer authentication (SCA). Dynamic linking ties the authentication to the specific amount and payee. This is **not an SCA exemption**, even when the payment is within the agreed limits.
3. Check the result returned by the bank. The bank rejects out-of-consent payments or payments submitted after consent was revoked at the bank. An accepted instruction is processed as a single immediate domestic payment via Faster Payments; an initiation confirmation does not establish settlement.

## Wireframes

Compare the [setup wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/PISP-VRP-3.3-Delegated-SCA-account-selection-@ASPSP.png) and [payment wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/VRP-Payments-with-delegated-SCA-1.png) with the [simulator definitions](/docs/vrp-payments-with-delegated-sca-wireframes). The simulator uses markers **101–106** for published payment items 1–6, so they do not collide with setup items. Setup items 10 and 11 and payment item 5a are written-only.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22, 22a |

Let the customer set or edit consent parameters, including a per-payment cap and currency, periodic limits, and ongoing or dated expiry. Capture any published supplementary information the bank requires.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

Offer at least one account selection route: enter supported account details, use saved details, or select the bank and choose an account there.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8f |

Explain recurring authority and show the PISP’s trading name at setup and revocation. Where applicable, identify the customer-facing provider in **On behalf of**, not the technical service provider.

### 4. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8b |

Show the consent parameters and the payer account identifier and/or selected bank.

### 5. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8c |

Make the PISP’s terms available on the consent screen.

### 6. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer that they will go to their bank.

### 7. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard handoff screen and message from the PISP to the bank.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 23 |

Offer account selection at the bank only if the customer did not supply the account at the PISP.

### 9. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28a |

Show all consent parameters at the bank during authentication or return redirection. Do not add a confirmation screen unless supplementary information is needed.

### 10. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28e |

Support multiple periodic limits in one consent. The bank may restrict a given period to calendar or consent alignment.

### 11. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Distinguish restrictions at setup from limits on individual payment orders in the bank’s direct channels.

### 12. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Give the customer time to review details before recognition-based biometrics, such as by requiring a tap to start authentication.

### 13. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19, 1 |

Require SCA at the bank for setup. Avoid extra steps unless supplementary information is needed, and do not add authentication steps beyond the bank’s direct journey.

### 14. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard return screen and message from the bank to the PISP.

### 15. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Display the bank’s setup response, including the VRP setup identifier if supplied.

### 101. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

**Payment item 1.** Let the customer provide the payee name and account identifier.

### 102. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28 |

**Payment item 2.** Show the payee name and any payee account identifier or payer details the customer entered for verification. Display of prefilled identifiers or payer details is optional. Include applicable payment information, such as amount and reference.

### 103. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19b |

**Payment item 3.** Require SCA for the specific payment, with the customer in session. Do not require an additional approval action beyond SCA.

### 104. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required capability | — |

**Payment item 4.** Support requesting and receiving Confirmation of Funds before submitting the payment. See items 5–9 in [Confirmation of Funds for PISPs](/docs/confirmation-of-funds-pisp). The ability to check funds does not replace consent validation or payment authentication.

### 105. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28d |

**Payment item 5.** Reject instructions outside the consent parameters or submitted under consent revoked at the bank, and return an appropriate response to the PISP.

### 106. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

**Payment item 6.** Show the information returned by the bank, including a payment identifier if supplied. If you offer refunds, incorporate the [Payment Refunds](/docs/payment-refunds) journey.

## Published payment item 5a: Direct-channel limits

Checklist ref **28f** requires the bank to match its direct online channels’ minimum and maximum limits for the payment type. These limits are separate from the consent limits.