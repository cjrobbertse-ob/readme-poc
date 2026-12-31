---
title: 'Copy of Combined PIS: Roundel Reference'
excerpt: >-
  Compare the combined Payment Initiation Services journey with the originals
  and their published guidance.
deprecated: false
hidden: true
metadata:
  robots: index
---
Compare nine Payment Initiation Services (PIS) journeys in one simulator while keeping the original journeys available for side-by-side review.

1. Open the [combined interactive journey](/docs/interactive-combined-pis) and select a variant and its options.
2. Open the matching original below to compare the screens and status. Use the published Customer Experience Guidelines (CEG) for the requirements that apply to your implementation.
3. Use the [validation guide](/docs/validate-combined-pis) to check each path. Open the [review page](/docs/review-combined-pis) to inspect the routes or the [wireframes](/docs/combined-pis-wireframes) to see how they are defined.

| Setting | Value |
| --- | --- |
| CEG version | v4.0.1 |
| Published source | [Payment Initiation Services guidelines](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/latest/) |
| Checklist | [Customer Experience Checklist](https://standards.openbanking.org.uk/customer-experience-guidelines/customer-experience-checklist/latest/) |

## Source journeys

| Variant | Original simulator | Published guidance |
| --- | --- | --- |
| Account Selection at PISP (payment initiation service provider) | [Original PISP journey](/docs/interactive-single-domestic-payments-acc-selection-pisp) | [Account Selection at PISP](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/); [Supplementary information](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-supplementary-information/latest/) |
| Account Selection at ASPSP (account servicing payment service provider, referred to here as the bank) | [Original ASPSP journey](/docs/interactive-single-domestic-payments-acc-selection-aspsp) | [Account Selection at ASPSP](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-aspsp/latest/) |
| Scheduled Payments | [Original scheduled payments journey](/docs/interactive-single-domestic-scheduled-payments) | [Single Domestic Scheduled Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-scheduled-payments/latest/) |
| Standing Orders | [Original standing orders journey](/docs/interactive-standing-orders) | [Standing Orders](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/standing-orders/latest/) |
| International Payments | [Original international payments journey](/docs/interactive-international-payments) | [International Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/international-payments/latest/) |
| Bulk or Batch Payments | [Original bulk and batch journey](/docs/interactive-bulk-batch-payments) | [Bulk / Batch Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/bulk-batch-payments/latest/) |
| Multi-authorisation Payments | [Original multi-authorisation journey](/docs/interactive-multi-authorisation-payments) | [Multi-authorisation Payments](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/multi-authorisation-payments/latest/) |
| Confirmation of Funds for PISPs | [Original funds-check journey](/docs/interactive-confirmation-of-funds-pisp) | [Confirmation of Funds for PISPs](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/confirmation-of-funds-pisp/latest/) |
| Payment Refunds | [Original refunds journey](/docs/interactive-payment-refunds) | [Payment Refunds](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/payment-refunds/latest/) |

## CEG Checklist Requirements & CX Considerations

Combined PIS uses its own roundel numbers because the same number can refer to different guidance in different source journeys. Each roundel describes an equivalent step in the combined simulator and links to the relevant source guidance. The combined numbers are not checklist references or a substitute for the published guidelines.

### 1. Minimum Set of Parameters

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 22 |

PISPs must either allow PSUs to specify the below minimum set of parameters or pre-populate them for the PSUs:

• Payment Amount and Currency (GBP for UK implementations).
• Payee Account Name.
• Payee Account Identification details (e.g. account number and sort code or additionally roll number or full IBAN).
• Payment Reference – This is optional but it is good practice to be populated for a payment.
• Any supplementary information required which the ASPSP has published as required and is specific to that ASPSP.

### 2. PSU payment Account Selection

| Type                      | Classification | Checklist ref |
| ------------------------- | -------------- | ------------- |
| CEG Checklist Requirement | Required       | 24            |

PISPs must provide PSUs at least one of the following options:

- Enter their Payer’s payment Account Identification details.
- PISPs must allow PSUs to enter their payment Account Identification details in at least one of the ways specified in the Open Banking Standard V3 Read/Write API Specifications (e.g. account number and sort code – with additional roll number if required, IBAN, PAN, Paym and other formats).
- Select their Account Identification details (this assumes they have been saved previously).
- Select their ASPSP in order to select their PSU payment Account from there later on in the journey.<br />

**_Note:_**_&#x20;In some of the above cases, PISPs may also need PSUs to provide their ASPSP name so that PISPs can check whether ASPSPs will be able to match the account identifier to the underlying PSU payment account.&#x20;_

**_Note 2:&#x20;_**_The use of IBAN as an identification of the payer account for UK ASPSPs is not expected to be heavily used as account and sortcode are the main account identifiers used in the UK. IBAN however will be used by non UK ASPSPs implementing Open Banking Standard and offering their services in the UK._

### 3. PSU Consent to PISP

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 8 |

PISPs must request for the PSUs’ consent to the payment in a clear and specific manner. PISPs must display the following information in the consent screen:

- Payment Amount and Currency (GBP for UK implementations).
- Payee Account Name.
- Payment Reference, and any supplementary info, if it has been entered by PSUs or pre-populated by PISPs in item 1.
- PSU payment Account Identification and/or the selected ASPSP (based on item 2 options).

**_Note:_**_&#x20;if PSU payment Account identification is provided by PSUs in item 2, PISPs could use this to identify and display the ASPSP without having to ask PSUs._

For Payee Account Identification details (e.g. account number and sort code or additionally roll number or full IBAN):

- If this has been provided by PSUs in item 1, then PISPs must also display this in the consent screen to allow PSUs to check and verify correctness.
- If this has been pre-populated by PISPs (e.g. in a eCommerce payment scenario) PISPs could choose whether to display this information or not.

### 4. Inform PSU of redirection

| Type | Classification |
| --- | --- |
| CX Consideration | Conditional |

PISPs should provide messaging to inform PSUs that they will be taken to their ASPSPs to complete the payment.

Example wording: "We will securely transfer to your ASPSP to authenticate and make the payment".

### 5. Redirection Screen

| Type | Classification |
| --- | --- |
| CX Consideration | Conditional |

Generic PISP to ASPSP redirection screen and message. Please refer to sections [Browser based redirection – PIS](https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/redirection-browser-based-redirection-pis/latest/), [App based redirection – PIS ](https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/redirection-app-based-redirection-pis/latest/)and [Effective use of redirection screens.](https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/redirection-section-b/latest/#Effective-use-redirection-screens)

### 6. Display payment amount

| Type                      | Classification | Checklist ref |
| ------------------------- | -------------- | ------------- |
| CEG Checklist Requirement | Required       | 28            |

ASPSPs must display as minimum the Payment Amount, Currency and the Payee Account Name to make the PSU aware of these details (unless an SCA exemption is being applied). These details must be displayed as part of the authentication journey on at least one of the following screens without introducing additional confirmation screens (unless supplementary information is required, refer to section [Single Domestic Payments – Supplementary info.](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-supplementary-information/latest/)

- ASPSPs' Authentication screen (recommended)
- ASPSP to PISP redirection screen

### 7. Inform of point of no return prior to authentication

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

- ASPSPs should inform PSUs about "their point of no return" for making the payment and that their payment will be made after authentication occurs. Example wording: "Authenticate to make payment".
- For recognition based biometrics (e.g. Face ID) which can be more immediate the biometric authentication should be invoked after a delay or through a call to action to allow the PSU the ability to view the details.<br />ASPSPs could display the balance of PSUs payment account (not shown on the user journey) as part of the authentication journey on any of the following screens:

1. ASPSPs’ Authentication screen.
2. ASPSP to PISP redirection screen.

Displaying the balance in this instance need not require any additional strong customer authentication.

- ASPSPs must ensure that they comply with their obligations relating to the FCA’s High Cost Credit Review: [Overdrafts consultation paper and policy statement (CP18/42)](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/cp18-42.pdf).

### 8. PSU to Authenticate

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 19, 1 |

SCA Authentication (including dynamic linking) must be the only action required at the ASPSPs (unless supplementary information required, refer to section [Single Domestic Payments – Supplementary info](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-supplementary-information/latest/). The ASPSP authentication must have no more than the number of steps that the PSU would experience when directly accessing the ASPSP channel.

### 9. ASP redirection to PISP

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

Generic ASPSP to PISP redirection screen and message. Please refer to section [Effective use of redirection screens](https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/redirection-section-b/latest/#Effective-use-redirection-screens).

### 10. PISP Confirmation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

PISPs must display the information received from the ASPSP. This information may include:

- The unique identifier assigned to the payment instruction by ASPSPs.
- The payment status (and status update date & time) – Confirmation of successful payment initiation.

If received by ASPSPs, PISPs must display any of the following information regarding initiation and execution of the payment:

- The expected payment execution date & time.
- The expected settlement date & time (i.e. the value date of the payment).
- The ASPSP charges (where applicable).

### 11. Provide save account details option

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

If PSUs provide their payment account identification details (as per item #2 options), the PISP could, with the consent of the PSU, save the account details for future transactions (such as making further payments or initiating refunds back to PSUs) where this is part of the payment initiation service explicitly requested by the PSU. For example, a merchant, upon request from the PSU, may initiate a refund back to the PSU, by instructing the same  PISP that initiated the initial PSU transaction to use the saved PSU payment account identification details as the beneficiary details for the refund. This will be dependant on the same  PISP being used by both the PSU and the merchant, their specific contractual terms and relevant regulatory obligations under GDPR/PSRs. Moreover, PISPs can use this consent to provide a hint of the PSU's identity using the customer identifier as part of the payment request  to enable the subsequent payment journey contemplated in section [Using an available exemption with a customer identifier](https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/rts-sca-exemptions-using-an-available-exemption-with-a-customer-identifier/latest/).

### 12. Report the domestic payment status

| Type                      | Classification | Checklist ref |
| ------------------------- | -------------- | ------------- |
| CEG Checklist Requirement | Recommended    | 27            |

Further Payment Status Update PISPs should follow up with ASPSPs in order to check and update the PSUs with the most updated information that can be received by ASPSPs in relation to the execution of the payment. For more details on Payment Status, please also refer to section [Payment Status](https://standards.openbanking.org.uk/customer-experience-guidelines/appendices/info-flow-payment-status/latest/).

### 13. Supplementary information

| Type                      | Classification | Checklist ref |
| ------------------------- | -------------- | ------------- |
| CEG Checklist Requirement | Required       | 20            |

ASPSPs must be able to introduce a step as part of the authentication journey to display supplementary information associated with that payment if required.

If the supplementary information screen is displayed ASPSPs must display as minimum the Payment Amount, Currency and the Payee Account Name to make the PSU aware of these details.

ASPSPs must allow PSUs to review as a part of the authentication process any supplementary Information.<br />The PSU can either proceed with the payment or cancel it on the same screen with items 7 & 8, using options with "equal prominence".

### 14. Display additional payment information

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

ASPSPs should display to PSUs any additional payment instruction information received from PISPs together with the supplementary information. This information may include the following:

- Payment Reference, if it has been entered by PSUs or pre-populated by PISPs in item.
- 1PSU payment Account Identification and/or the selected ASPSP (based on item 2 options).
- Payee Account Identification details (e.g. account number and sort code or additionally roll number or full IBAN).

ASPSPs should display the balance of PSUs payment account (see section [Authentication methods](https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/latest/) for clarification on SCA requirements), provided that they are able to do so on the same authentication screen.

- It is up to ASPSP to consider relevant obligations relating to the FCA's: [Overdrafts consultation paper and policy statement (CP18/42)](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/cp18-42.pdf)<br />and [High-Cost Credit Review: Overdraft policy statement (PS19/16)..](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/ps19-16.pdf)

### 15. Inform of point of no return

| Type | Classification |
| --- | --- |
| CX Consideration | Recommended |

ASPSPs should inform PSUs about their "point of no return" for making the payment and that their payment will be made after pressing the Proceed button. Example wording: "Press Proceed to make payment".<br />_In principle, while the PSU has the ability to cancel an authentication journey the expectation is for the ASPSP to redirect the PSU to the domain of the TPP and send the appropriate error code and description to the TPP, as supported by the OIDC Redirect Model._

### 16. Return to the PISP before checking funds

| Type             | Classification |
| ---------------- | -------------- |
| CX Consideration | Recommended    |

Use the standard return screen and message to send the customer back to the PISP. See [funds-check item 4](/docs/confirmation-of-funds-pisp#4-cx-consideration).

### 17. Choose the debit account at the bank

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 23 |

Let the customer choose the account to debit if the PISP did not send a selected payer account. See [ASPSP item 9](/docs/single-domestic-payments-acc-selection-aspsp#9-ceg-checklist-requirement).

### 18. Show the requested date or schedule

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 21 |

Let the customer choose the expected execution date for a scheduled payment or the schedule for a standing order, or prefill and display it. For a fixed-term standing order, include the final payment details or number of payments. See [scheduled payment item 3](/docs/single-domestic-scheduled-payments#3-ceg-checklist-requirement) and [standing order item 2](/docs/standing-orders#2-ceg-checklist-requirement).

### 19. Distinguish a direct Yes or No from initiation

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 29a, 29b |

If the bank can answer directly, it must return **Yes** or **No** based on the same factors it uses in its direct channel. It must still return **No** for insufficient funds even if it allows initiation. See [funds-check item 6](/docs/confirmation-of-funds-pisp#6-ceg-checklist-requirement).

### 20. Determine funds availability from bank data

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Conditional | 29a, 29b |

If the bank cannot adequately answer **Yes** or **No** directly, it must provide enough information for the PISP to determine availability. This replaces the direct response; it is not an extra step after it. See [funds-check item 7](/docs/confirmation-of-funds-pisp#7-ceg-checklist-requirement).

### 21. Report scheduling or setup separately from execution

| Type | Classification | Checklist ref |
| --- | --- | --- |
| CEG Checklist Requirement | Required | 25, 26 |

Display the confirmation information returned by the bank, including expected execution or settlement timing if supplied. Scheduling a payment or setting up a standing order does not mean a payment has executed. See [scheduled payment item 11](/docs/single-domestic-scheduled-payments#11-ceg-checklist-requirement) and [standing order item 11](/docs/standing-orders#11-ceg-checklist-requirement).