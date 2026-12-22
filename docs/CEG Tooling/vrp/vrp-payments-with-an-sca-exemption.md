---
title: VRP Payments with SCA Exemption
excerpt: >-
  Trace VRP consent setup, eligible later payments, rejection and notifications
  to the published guidance.
hidden: false
---
Set up variable recurring payment (VRP) consent with strong customer authentication (SCA), then check how later payments are handled within that consent.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published | 18 March 2026 |
| Published source | [VRP Payments with SCA exemption](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-with-an-sca-exemption/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |
| Interactive journey | [Open the interactive journey](/docs/interactive-vrp-payments-with-an-sca-exemption) |

## User journey

1. At the payment initiation service provider (PISP), set or edit your consent parameters: fixed payee, maximum per payment, cumulative limits for defined periods, and whether consent is ongoing or expires on a specified date.
2. Review the parameters and authenticate with the account servicing payment service provider (ASPSP, typically your bank). SCA is required to **set up** this consent. The PISP then displays the setup confirmation returned by the bank.
3. When the PISP later initiates a payment, the bank checks it against the consent. It rejects payments outside the parameters or after revocation. An eligible payment may proceed without you present or authenticating again if an applicable exemption is used. The bank can still require SCA in exceptional circumstances.
4. Check the initiation notification. **Initiated** does not mean completed or settled.

## Wireframes and numbering

Compare the published [consent setup wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/PISP-VRP-1.3-SCA-exemption-account-selection-@PISP.png) and [payment wireframe](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/1Z-6.1.1-Variable-Payments-with-SCA-exemption-2.png) with the [simulator’s wireframe definitions](/docs/vrp-payments-with-an-sca-exemption-wireframes). Setup markers follow the written guidance, including **8** for bank-side account selection and **9** for displaying consent parameters. Since the published images reuse numbers, the simulator labels payment items 1–4 as **101–104**. Setup items 10 and 11 and payment item 3a are written-only.

## CEG Checklist Requirements & CX Considerations

### 1. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22, 22a |

Let the customer set the consent parameters or edit prefilled parameters. Include the fixed payee, maximum amount per payment, periodic limits and consent duration.

### 2. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 24 |

Let the customer identify the debit account or choose the bank where they will select it.

### 3. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8f |

Explain that the consent covers variable recurring payments and identify the provider.

### 4. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8b |

Display the consent parameters and applicable payer information on the consent screen.

### 5. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8c |

Make the terms available to view at consent.

### 6. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Tell the customer that they will go to their bank.

### 7. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard redirect screen and message from the PISP to the bank.

### 8. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 23 |

Let the customer select the debit account at the bank when the account was not selected at the PISP.

### 9. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28a, 28b |

Show the consent parameters at the bank during the authentication journey.

### 10. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28e |

Support periodic limits, including multiple periodic limits within a single consent.

### 11. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Distinguish restrictions on setting up a consent from limits on individual payments made under it.

### 12. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Give the customer time to review before triggering recognition-based biometrics.

### 13. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19, 1 |

Apply SCA for consent setup without adding authentication steps beyond the bank’s direct journey.

### 14. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Use the standard return screen and message from the bank to the PISP.

### 15. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 26a |

Show the consent setup confirmation information returned by the bank.

### 101. CX Consideration

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Required capability | — |

**Payment item 1.** The written requirement says the PISP must be able to request a funds check before a VRP. The accompanying wireframe refers to a sweeping payment instead. Do not read this as a requirement to check funds on every payment. See items 5–9 in [Confirmation of Funds for PISPs](/docs/confirmation-of-funds-pisp) for the linked behaviour. A positive check does not establish execution.

### 102. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28d |

**Payment item 2.** Reject payments outside the consent parameters or after consent revocation, and return an appropriate response to the PISP.

### 103. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 28c |

**Payment item 3.** Use the Trusted Beneficiary exemption or another available exemption when applicable. The bank decides whether an exemption applies and may still require SCA in exceptional circumstances, such as suspected fraud.

### 104. CEG Checklist Requirement

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

**Payment item 4.** Notify the customer of successful initiation and give them the payment details. The PISP should notify the customer when initiation fails and may notify them before initiation. A notification of initiation must not imply completion.

## Published payment item 3a: Direct-channel limits

Checklist ref **28f** requires the bank to match the minimum and maximum payment limits for the payment type in its direct online channels. These limits are separate from the limits the customer agreed to in the VRP consent.