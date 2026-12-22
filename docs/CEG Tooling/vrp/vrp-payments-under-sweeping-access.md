---
title: VRP Payments under Sweeping Access
excerpt: >-
  Follow sweeping consent, first-period proration, and later payment outcomes
  against the published guidelines.
---
Set up a variable recurring payment (VRP) consent for sweeping and check whether a later transfer stays within the agreed limits.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [VRP Payments under Sweeping Access](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-under-sweeping-access/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |
| Interactive journey | [Open the interactive journey](/docs/interactive-vrp-payments-under-sweeping-access) |

## User journey

1. At the payment initiation service provider (PISP), set or edit a fixed destination for transfers between accounts you hold, the maximum per payment, cumulative limits and consent duration. The PISP must attest that the activity meets the published definition of sweeping.
2. Review the agreement and complete strong customer authentication (SCA) at the account servicing payment service provider (ASPSP, usually your bank). Confirming a consent does not initiate a payment.
3. The PISP can request Confirmation of Funds before a later sweep. The bank verifies consent and applies the appropriate exemption when eligible. Each accepted sweep is a single immediate domestic payment via Faster Payments.
4. Check the initiation notification. It does not confirm execution or settlement.

## First partial calendar period

Prorate the cumulative cap for the first partial period when it aligns to the calendar, not the per-payment cap. Multiply the full cap by the number of eligible days remaining, including the start date, then divide by the number of days in the calendar period. A GBP 31.00 monthly cap starting on 15 October gives a GBP 17.00 cap for October (17 of 31 days) and GBP 31.00 in subsequent full months. A consent-aligned period starts with the full cap. This exact-value example does not assume any rounding rule.

## Wireframes

Compare the published [setup wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-6.1.5-Sweeping-Consent-setup-account-selection-@PISP-1.png) and [payment wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/1Z-6.1.5-Sweeping-Variable-Payments-with-SCA-exemption-2.png) with the [simulator definitions](/docs/vrp-payments-under-sweeping-access-wireframes). The simulator follows the written item numbers. To distinguish payment items 1–4 from setup items, it uses markers 101–104. In the published payment wireframe, callout 2 discusses the exemption; written payment item 2 is about rejection.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22b |

Let the customer enter or edit the payee name and identifier, per-payment and periodic limits (GBP for UK implementations), and ongoing or dated expiry.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

Offer at least one supported route: enter account details, choose a saved account, or choose the bank and select the account there.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8f |

Explain the recurring authority and show the PISP’s trading name at setup and revocation. Use **On behalf of** only for the applicable customer-facing provider, not the technical service provider.

### 4. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8b |

Show the consent parameters and the payer account identifier and/or selected bank.

### 5. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8c |

Make the terms available at consent.

### 6. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer they will go to their bank.

### 7. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard redirect screen and message from the PISP to the bank.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 23 |

Allow account selection at the bank if the customer did not already supply the account at the PISP.

### 9. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28a |

Show the consent parameters during authentication or return redirection. Do not add a separate confirmation screen unless supplementary information is needed.

### 10. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28e |

Support multiple periodic limits within one consent. The bank may restrict a given period to one alignment. For calendar-aligned limits, prorate the first partial period as described above.

### 11. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Keep restrictions on consent setup distinct from direct-channel limits that apply to an individual payment order.

### 12. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28b |

Tell the customer and add the payee to Trusted Beneficiaries, or use Transfer to Self where more appropriate.

### 13. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Allow time to review before recognition-based biometrics, for example by requiring a tap to start authentication.

### 14. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19, 1 |

Require SCA to set up consent. Avoid extra steps unless supplementary information is needed, and do not add authentication steps beyond the bank’s direct journey.

### 15. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard return screen and message from the bank to the PISP.

### 16. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 26a |

Show setup confirmation information returned by the bank, including the setup identifier if supplied.

### 101. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required capability | — |

**Payment item 1.** The PISP must be able to request and receive Confirmation of Funds before initiating a sweep. See items 5–9 of [Confirmation of Funds for PISPs](/docs/confirmation-of-funds-pisp). A positive answer does not override the consent or guarantee execution.

### 102. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28d |

**Payment item 2.** Reject payments outside the consent parameters or after consent was revoked at the bank, and return an appropriate response to the PISP.

### 103. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 28c |

**Payment item 3.** For eligible payments, apply the Trusted Beneficiary exemption or use Transfer to Self for eligible same-bank payments. Require SCA only in exceptional, objectively justified circumstances.

### 104. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

**Payment item 4.** Notify the customer of successful initiation and provide the payment details. A failure notification is recommended; an advance notification is optional.

## Published payment item 3a: Direct-channel limits

Checklist ref **28f** requires the bank to match its direct online channel minimum and maximum payment limits for the payment type. These limits do not replace the consent limits.