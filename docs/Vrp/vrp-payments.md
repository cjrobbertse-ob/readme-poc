---
title: Variable Recurring Payments (VRP)
excerpt: Compare all three VRP variants and their checklist requirements in one guide.
---
Compare how you set up variable recurring payment (VRP) consent and initiate a later payment under SCA exemption, sweeping access, or delegated SCA.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [SCA exemption](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-with-an-sca-exemption/latest/) (see all three sources below) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |

1. At the payment initiation service provider (PISP), set or edit the per-payment cap, cumulative limits, and duration. Review the terms and the selected account or bank.
2. Set up consent using strong customer authentication (SCA) at the account servicing payment service provider (ASPSP), usually your bank. Setup does not initiate a payment.
3. Follow the later payment path for your variant. The bank checks active consent and its limits. Initiation does not establish execution or settlement.

| Variant and published source | Later payment |
| --- | --- |
| [SCA exemption](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-with-an-sca-exemption/latest/) | Consent names a fixed payee. An eligible payment may proceed unattended if the bank applies an exemption. The bank may still require SCA exceptionally. |
| [Sweeping access](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-under-sweeping-access/latest/) | The PISP attests that the transfer to an agreed account the customer holds qualifies as sweeping. Use Trusted Beneficiary or Transfer to Self where eligible. An accepted sweep is a single immediate domestic payment via Faster Payments. |
| [Delegated SCA](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-with-delegated-sca/latest/) | The customer selects the payee and authenticates each payment in session at the PISP. Dynamic linking ties approval to the specific amount and payee. This is not an exemption. An accepted instruction is a single immediate domestic payment via Faster Payments. |

[Run the combined simulator](doc:interactive-vrp-payments) or [review the source mapping](doc:review-vrp-payments).

## Sweeping: first partial calendar period

Prorate the cumulative cap, not the per-payment cap. Multiply the full limit by the eligible days including the start date, then divide by the days in the period. Starting on 15 October, the GBP 31.00 full-month limit becomes GBP 17.00 for 17 of 31 days. Later full months use GBP 31.00. Consent-aligned periods start with the full cap. This example does not assume a rounding rule.

## CEG Checklist Requirements & CX Considerations

### 1. Set consent parameters

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22, 22a; 22b for sweeping |

Let customers edit the per-payment cap, currency, periodic limits and duration. Capture the fixed payee for exemption, the destination name and identifier for sweeping, and supplementary information the bank requires for delegated SCA.

### 2. Choose the debit account route

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

Offer a supported route: enter account details, select saved details or choose the bank to select the account there. The delegated SCA example uses bank selection.

### 3. Explain recurring authority

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8f |

Explain what the consent covers. Show the PISP trading name at setup and revocation where applicable. Use **On behalf of** for the applicable customer-facing provider, not the technical service provider.

### 4. Display consent details

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8b |

Show the parameters and payer identifier and/or selected bank.

### 5. Make terms available

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8c |

Let customers view terms on the consent screen.

### 6. Explain the handoff

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell customers they will go to their bank.

### 7. Redirect to the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard redirect screen and message.

### 8. Select an account at the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 23 |

Show bank-side selection if the account was not already supplied.

### 9. Review at the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28a; also 28b for SCA exemption |

Show the consent parameters during authentication or return redirection. For sweeping and delegated SCA, avoid a separate confirmation unless supplementary information is needed.

### 10. Set sweeping periodic limits

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28e |

Support multiple periodic limits and prorate the first partial calendar-aligned sweeping period. The bank may restrict a given period to one alignment.

### 12. Review before biometrics

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Allow time to review before triggering recognition-based biometrics. Sweeping source: setup item 13.

### 13. Authenticate setup

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19, 1 |

Require bank SCA for setup with no more authentication steps than the bank’s direct journey. Sweeping source: setup item 14.

### 14. Return to the PISP

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard return screen and message. Sweeping source: setup item 15.

### 15. Confirm setup

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 26a for exemption and sweeping; 25, 26 for delegated SCA |

Display the bank’s confirmation, including the setup ID if supplied. Sweeping source: setup item 16.

### 16. Set up Trusted Beneficiary for sweeping

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28b |

Tell the customer and add the payee to Trusted Beneficiaries, or use Transfer to Self where more appropriate. Sweeping source: setup item 12.

### 101. Support a funds check

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required | — |

Exemption and sweeping payment item 1: support [Confirmation of Funds for PISPs](doc:confirmation-of-funds-pisp) before initiation. This is a capability, not a check required every time. The exemption written guidance refers to a VRP; the image refers to a sweep.

### 102. Reject payments outside consent

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28d |

Exemption and sweeping written payment item 2: reject attempts outside consent or after revocation. Sweeping’s image callout 2 discusses the exemption instead.

### 103. Apply a later-payment exemption when eligible

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 28c |

Exemption and sweeping payment item 3: the bank applies an available exemption when eligible. It can still require SCA exceptionally. The sweeping example uses Trusted Beneficiary, not Transfer to Self.

### 104. Notify the customer of initiation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Exemption and sweeping payment item 4: notify the customer of successful initiation and show payment details. Failure notification is recommended; advance notification is optional.

### 201. Identify the payee

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

Delegated SCA payment item 1: let the customer provide payee name and account identifier.

### 202. Verify the payment details

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28 |

Delegated SCA payment item 2: show the payee and any entered payee account or payer details, plus relevant payment information. Display of prefilled identifiers is optional.

### 203. Authenticate this payment

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19b |

Delegated SCA payment item 3: require in-session SCA for the specific amount and payee. Do not require additional approval beyond SCA.

### 204. Support a pre-submission funds check

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required | — |

Delegated SCA payment item 4: support requesting and receiving a funds response before submission. It does not replace authentication or consent checks.

### 205. Check consent after payment authentication

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28d |

Delegated SCA payment item 5: the bank rejects an authenticated instruction outside consent or after revocation and returns an appropriate response.

### 206. Display the bank result

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Delegated SCA payment item 6: show the bank result and payment identifier if supplied. If you offer refunds, include the [Payment Refunds](doc:payment-refunds) journey.

## Written guidance without screen markers

Setup item 10 (ref 28e) also applies to exemption and delegated SCA: support multiple periodic limits and the appropriate alignment. Setup item 11 in all three sources separates restrictions on setup from limits on individual orders. Payment item 3a for exemption and sweeping or 5a for delegated SCA (ref 28f) requires matching the bank’s direct-channel minimum and maximum for the payment type independently of consent limits.