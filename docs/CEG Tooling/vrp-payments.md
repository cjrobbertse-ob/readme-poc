---
title: 'Variable Recurring Payments: Combined Guidance'
excerpt: >-
  Compare VRP consent and payment initiation across SCA exemption, sweeping
  access and delegated SCA.
---
Compare how variable recurring payment (VRP) consent and later payment initiation work across three Open Banking journeys.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published source | [SCA exemption](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-with-an-sca-exemption/latest/), [Sweeping access](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-under-sweeping-access/latest/), [Delegated SCA](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/vrp-payments-with-delegated-sca/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |

1. Open the [combined simulator](/docs/interactive-vrp-payments) and select a variant, account-selection route and scenario.
2. Authenticate consent with the bank. Setting up consent does not initiate a payment.
3. Simulate the later payment, then compare the outcome with the corresponding original journey below.

| Variant | What changes after consent | Original journey |
| --- | --- | --- |
| SCA exemption | The bank may apply an available strong customer authentication (SCA) exemption. It can still request SCA. | [SCA exemption simulator](/docs/interactive-vrp-payments-with-an-sca-exemption) |
| Sweeping access | A transfer to the customer's savings account is checked against consent limits, including a prorated first-period limit in this example. | [Sweeping access simulator](/docs/interactive-vrp-payments-under-sweeping-access) |
| Delegated SCA | The customer authenticates each payment at the payment initiation service provider (PISP). The bank still checks the consent. | [Delegated SCA simulator](/docs/interactive-vrp-payments-with-delegated-sca) |

Use the [wireframes](/docs/vrp-payments-wireframes), [review page](/docs/review-vrp-payments), and [validation guide](/docs/validate-vrp-payments) to check the combined simulator.

## CEG Checklist Requirements & CX Considerations

The following roundel numbers are local to the combined simulator. Use the original guidance for published numbering and written-only items.

### 1 Consent parameters

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22, 22a |

Let the customer set or edit the parameters that apply to the consent. The simulator uses fixed sample values to make the journeys comparable.

### 2 Debit account selection

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 23, 24 |

Let the customer select the debit account where the journey calls for it. The delegated SCA example selects it at the bank.

### 3 Review and terms

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8b, 8c, 8f |

Explain what the customer is agreeing to, show the consent parameters and make the terms available to view.

### 4 Bank review

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28a, 28b, 28e |

Show the consent parameters at the bank, including the applicable periodic limits.

### 5 Setup authentication

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19, 1 |

Apply SCA at setup. Give the customer time to review before triggering recognition-based biometrics.

### 6 Consent confirmation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 26a |

Show the consent setup confirmation information returned by the bank. Do not imply that any payment has been initiated.

### 7 Consent checks

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28d |

Reject payments outside the consent parameters or after revocation. Check bank direct-channel limits separately, as covered by **28f**.

### 8 Later payment exemption

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 28c |

The bank determines whether an available exemption applies. An unattended attempt does not proceed when the bank requires additional SCA in these examples.

### 9 Delegated payment authentication

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19b |

Require strong customer authentication (SCA) for the later payment while the customer is in session at the PISP. Tie the authentication to the displayed amount and payee. Do not require a separate approval action beyond SCA or submit the instruction if authentication is incomplete. See [delegated SCA guidance item 103](/docs/vrp-payments-with-delegated-sca#103-ceg-checklist-requirement), which corresponds to published payment roundel 3.

### 10 Initiation result

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Show the bank's initiation result and the details of an accepted initiation. Do not imply execution or settlement.