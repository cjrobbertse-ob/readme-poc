---
title: 'Combined VRP: Roundel Reference'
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

PISPs **must either** allow PSUs to specify consent parameters **or** pre-populate them for the PSUs enabling the PSU to amend any of them as required.

The PSU can be treated as having given explicit consent for each VRP Payment under a VRP Consent, provided that:

- the payee is fixed;
- although the amount cannot be fixed in advance, there are clear parameters around the permitted value, such as maximum individual payment amount, maximum total value in a month or year etc.

**Standardised Set of Consent Parameters**\[1]

- Payee Account Name.
- Payee Account Identification details (e.g. account number and sort code or additionally roll number or full IBAN).
- Maximum amount per payment and Currency (GBP for UK implementations).
- Maximum amount per time window\*.
- Expiry Date (Ongoing or a Specific Date).

Any supplementary information required which the ASPSP has published as required and is specific to that ASPSP.

\*time window – Day/Week/Fortnight/Month/Half Year/Year

Note: Max amount per time window can be aligned to start from the date of consent creation or lined up with a calendar period.

If the max amount per time window is aligned to the calendar period, the calculation of the limit is pro-rated in the first period to the remaining number of days. For example, refer to the link in the API specifications section below.

### 2 Debit account selection

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 23, 24 |

PSU payment Account Selection

PISPs **must** provide PSUs at least one of the following options:

- Enter their Payer’s payment Account Identification details.
  - PISPs **must** allow PSUs to enter their payment Account Identification details in at least one of the ways specified in the Open Banking Standard V3 Read/Write API Specifications (e.g. account number and sort code – with additional roll number if required, IBAN, PAN, and other formats).
- Select their Account Identification details (this assumes they have been saved previously).
- Select their ASPSP in order to select their PSU payment Account from there later on in the journey.

_Note 1: In some of the above cases, PISPs may also need PSUs to provide their ASPSP name so that PISPs can check whether ASPSPs will be able to match the account identifier to the underlying PSU payment account._

_Note 2: The use of IBAN as an identification of the payer account for UK ASPSPs is not expected to be heavily used as account and sortcode are the main account identifiers used in the UK. IBAN however will be used by non UK ASPSPs implementing Open Banking Standard and offering their services in the UK._

### 3 Review and terms

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8b, 8c, 8f |

Use of clear language to the PSU that they will be consenting to give the PISP the ability to initiate payment on a (sporadically or periodically) recurring basis.

PISPs **must** display the company’s trading name/brand name (i.e. the Client Name) to the PSU during the setup and revocation of consent. If the PISP is only trading with its registered company name then it **must** display that name to the PSU.

If there is a customer-facing service provider (e.g., Merchant) who is not a PISP but has a commercial relationship with a PISP and is providing the end service to the end-user, the PISP must ensure the software statement reflects this information correctly so that it can be displayed accurately to the PSU on the PIS-VRP ASPSP Dashboard.

This could occur in Merchant journeys for example, where the Merchant contracts with a PISP to provide Variable Recurring Payment as a payment option on their platform.

PISPs **must** also, populate the customer-facing service provider company name in the ‘On behalf of’’ field of the software statement, in order to inform the ASPSP about the relationship and allow the ASPSP to be able to display this information to the PSU (please refer to item #5). Only in instances where there is a customer-facing service provider acting on behalf of the PISP, the ‘On Behalf of’ name **must** be displayed to the PSU. PISPs **must not** populate the ‘ On behalf of’ field with the details of their TSP.

### 4 Bank review

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28a, 28b, 28e |

Additional Parameters

ASPSPs must allow PSUs to select the payment account to complete the VRP setup only if the PSU has not provided it to the PISP in item 1.

It is up to ASPSP to consider relevant obligations relating to the FCA’s High Cost Credit Review: Overdrafts consultation paper and policy statement (CP18/42) & (PS19/16)”.

### 5 Setup authentication

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19, 1 |

SCA Authentication **must** be the only action required at the ASPSPs (unless supplementary information required, refer to section Single Domestic Payments – Supplementary info.

The ASPSP authentication **must** have no more than the number of steps that the PSU would experience when directly accessing the ASPSP channel.

### 6 Consent confirmation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 26a |

PISP Confirmation

PISPs **must** display the information received from the ASPSP. This information **may** include:

- The unique identifier assigned to the VRP setup by ASPSPs.

### 7 Consent checks

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28d |

Reject payments outside the consent parameters or after revocation. Check bank direct-channel limits separately, as covered by **28f**.

### 8 Later payment exemption

| Type                      | Classification | Checklist ref |
| ------------------------- | -------------- | ------------- |
| CEG Checklist Requirement | Conditional    | 28c, 28f      |

ASPSP **must** apply for the Trusted Beneficiary SCA exemption or **could** choose an alternative available SCA exemption when the PISP initiates a VRP payment within the VRP consent parameters.

Note: There may be instances where an ASPSP **may** require SCA, even if the payment is made is to a trusted beneficiary, for example, suspicion of fraud. However, the ASPSP **must** only do so in exceptional circumstances with an objective approach and in line with the proportionality requirements of the PSRs.

ASPSPs **must** offer the same minimum and maximum payment limits for payment types, as they offer in their direct online channels.

### 9 Delegated payment authentication

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19b |

Require strong customer authentication (SCA) for the later payment while the customer is in session at the PISP. Tie the authentication to the displayed amount and payee. Do not require a separate approval action beyond SCA or submit the instruction if authentication is incomplete. See [delegated SCA guidance item 103](/docs/vrp-payments-with-delegated-sca#103-ceg-checklist-requirement), which corresponds to published payment roundel 3.

### 10 Initiation result

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

PISPs **must** provide messaging to inform PSUs that VRP payment has been successfully initiated with their ASPSP.

PISPs **must** provide the PSU with all information related to the VRP payment after the payment has been successfully initiated.

The PISP **should** provide the PSU with a notification for a failed payment initiation.

Note: PISPs **may** notify the PSU before initiating each VRP payment.

### 11 Display consent parameters

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8c |

Show the parameters that apply to the selected variant before asking the customer to agree, including limits, duration and any fixed payee or destination.

### 12 Make terms available

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8f |

Terms

PISPs **must** enable the PSUs to view their Terms on the consent screen.

### 13 Explain the next step

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

PISPs **should** provide messaging to inform PSUs that they will be taken to their ASPSPs to complete the payment.

Example wording: "We will securely transfer to \[YOUR ASPSP] to authenticate“.

### 14 Explain the redirect to the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Generic PISP to ASPSP redirection screen and message. Please refer to sections **_Browser based redirection – PIS, App based redirection – PIS_** and **_Effective use of redirection screens_**. **_\[Note: need to add links when going live]_**

### 15 Select the debit account at the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 24 |

PSU payment Account Selection

PISPs **must** provide PSUs at least one of the following options:

- PISPs must allow PSUs to enter their payment Account Identification details in at least one of the ways specified in the OBL V3 Read/Write API Specifications (e.g. account number and sort code – with additional roll number if required, IBAN, PAN, Paym and other formats).Enter their Payer’s payment Account Identification details.
- Select their Account Identification details (this assumes they have been saved previously).
- Select their ASPSP in order to select their PSU payment Account from there later on in the journey.

_Note 1: In some of the above cases, PISPs may also need PSUs to provide their ASPSP name so that PISPs can check whether ASPSPs will be able to match the account identifier to the underlying PSU payment account._

_Note 2: The use of IBAN as an identification of the payer account for UK ASPSPs is not expected to be heavily used as account and sortcode are the main account identifiers used in the UK. IBAN however will be used by non UK ASPSPs implementing OBL standards and offering their services in the UK._

### 16 Allow review before biometrics

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

For recognition based biometrics (e.g. Face ID) which can be more immediate the biometric authentication **should** be invoked after a delay or through a call to action to allow the PSU the ability to view the details.

### 17 Explain the Trusted Beneficiary exemption

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Explain when the bank adds the destination to Trusted Beneficiaries. This applies to the illustrated sweeping variant, not all VRP setups.

### 18 Explain the return to the provider

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CX Consideration | Recommended | — |

Generic ASPSP to PISP redirection screen and message. Please refer to section **_Effective use of redirection screens._**

### 19 Support Confirmation of Funds before initiation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | See source |

The PISP **must** be able to submit a CoF request prior to making VRP payment and **must** receive a response back from the ASPSP.  Please refer to section **_Confirmation of Funds for PISP – Y/N Response – Requirements #5 to #9_**

### 20 Specify the delegated payment payee

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | See source |

Let the customer specify the payee for the individual payment. The simulator uses a fixed sample payee. See [delegated payment guidance item 101](/docs/vrp-payments-with-delegated-sca#101-ceg-checklist-requirement).

### 21 Show the delegated payment for verification

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | See source |

Show the payment details so the customer can verify them before authenticating. See [delegated payment guidance item 102](/docs/vrp-payments-with-delegated-sca#102-ceg-checklist-requirement).

### 22 Show sweeping periodic limits

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 28e |

Show the applicable periodic limits, including the prorated first period in this example. See [sweeping setup item 10](/docs/vrp-payments-under-sweeping-access#10-ceg-checklist-requirement).

### 23 Payment rules

| Type                      | Classification | Checklist ref |
| ------------------------- | -------------- | ------------- |
| CEG Checklist Requirement | Required       | 8b            |

PSU Consent to PISP

PISPs **must** display the following information in the consent screen:

- Consent Parameters (as provided in item 1.)
- Payer Information
  - PSU payment Account Identification and/or the selected ASPSP (based on item 2 options).  Note: if PSU payment Account identification is provided by PSUs in item 2, PISPs **could** use this to identify and display the ASPSP without having to ask PSUs.

### 24 Display Consent parameters

| Type                      | Classification | Checklist ref |
| ------------------------- | -------------- | ------------- |
| CEG Checklist Requirement | Required       | 28a, 28b      |

ASPSPs **must** display all the consent parameter(s) provided by the PISP.

These details **must** be displayed as part of the authentication journey on at least one of the following screens without introducing additional confirmation screens (unless supplementary information is required, refer to section **_Single Domestic Payments – Supplementary info._**

- ASPSPs’ Authentication screen (recommended).
- ASPSP to PISP redirection screen

Note: The ASPSP **must** inform the PSU that the payee will be added to their Trusted Beneficiary list or **could** choose an alternative available SCA exemption for subsequent payments made by the PISP.

## Source roundel coverage

Payment roundels are shown below by their guidance item IDs (101 and up) to distinguish them from setup roundels.

| Source | Setup: Source → Combined | Later payment: Source → Combined |
| --- | --- | --- |
| [SCA exemption](/docs/vrp-payments-with-an-sca-exemption) | 1–9 → 1, 2, 3, 11, 12, 13, 14, 15, 4; 12–15 → 16, 5, 18, 6 | 101–104 → 19, 7, 8, 10 |
| [Sweeping access](/docs/vrp-payments-under-sweeping-access) | 1–10 → 1, 2, 3, 11, 12, 13, 14, 15, 4, 22; 12–16 → 17, 16, 5, 18, 6 | 101–104 → 19, 7, 8, 10 |
| [Delegated SCA](/docs/vrp-payments-with-delegated-sca) | 1–9 → 1, 2, 3, 11, 12, 13, 14, 15, 4; 12–15 → 16, 5, 18, 6 | 101–106 → 20, 21, 9, 19, 7, 10 |

Setup item 11, setup item 10 outside sweeping, and the direct-channel limit guidance (checklist 28f) are written-only in the source journeys. The combined simulator does not create extra roundels for those items.