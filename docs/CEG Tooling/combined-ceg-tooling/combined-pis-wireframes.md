---
title: 'Wireframes: Combined PIS'
excerpt: Screen, option and route definitions for the combined PIS simulator.
hidden: true
---
Use these screen definitions to run nine Payment Initiation Services (PIS) variants in one simulator. All accounts, payments, funding decisions and authentication steps are simulated.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Combined PIS |
| Service | PIS |
| Guidance page | combined-pis |
| Start screen | Review at provider |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Review at provider | PISP |
| Authenticate | ASPSP |
| Review at bank | ASPSP |
| Return to provider | Redirect |
| Check funds | PISP |
| Show outcome | PISP |

## Options

| Option | Choice | Default | Available when | Description |
| --- | --- | --- | --- | --- |
| Variant | Account Selection at PISP | Yes | | Choose how the payer account is provided. |
| Variant | Account Selection at ASPSP | | | Choose the payer account at the bank after authentication. |
| Variant | Scheduled Payments | | | Schedule a one-off payment. |
| Variant | Standing Orders | | | Set up a fixed-term or ongoing order. |
| Variant | International Payments | | | Review exchange rates, fees and charges. |
| Variant | Bulk or Batch Payments | | | Review complete and incomplete groups of payments. |
| Variant | Multi-authorisation Payments | | | Follow an order that needs two approvals. |
| Variant | Confirmation of Funds for PISPs | | | Check whether funds cover a staged payment. |
| Variant | Payment Refunds | | | Choose whether to share details for a possible refund. |
| Payer route | Saved account | Yes | Variant is Account Selection at PISP | Use the sample account ending 1234. |
| Payer route | Enter sample account | | Variant is Account Selection at PISP | Use sample details for the account ending 5678. |
| Payer route | Choose at bank | | Variant is Account Selection at PISP | Follow the original PISP simulator's bank-selection variation. |
| Payer route | Not applicable | | Variant is not Account Selection at PISP | |
| Scenario | Payment initiated | Yes | Variant is Account Selection at PISP or Account Selection at ASPSP | Complete the standard path. |
| Scenario | Authentication fails | | Variant is Account Selection at PISP or Account Selection at ASPSP | No payment is initiated. |
| Scenario | Supplementary information required | | Variant is Account Selection at PISP | Review a simulated overdraft warning. |
| Scenario | Requested date available | | Variant is Scheduled Payments | Schedule for the requested date. |
| Scenario | Bank proposes a different date | | Variant is Scheduled Payments | Review the new date before deciding. |
| Scenario | Dates unchanged | | Variant is Standing Orders | Keep the requested dates. |
| Scenario | Different execution date | | Variant is Standing Orders | Review the adjusted October date. |
| Scenario | Complete bulk | | Variant is Bulk or Batch Payments | Use one debit account and shared scheme and date. |
| Scenario | Bulk missing debit account | | Variant is Bulk or Batch Payments | Supply one debit account at the bank. |
| Scenario | Complete batch | | Variant is Bulk or Batch Payments | Keep the per-payment account and date details. |
| Scenario | Batch missing shared scheme and date | | Variant is Bulk or Batch Payments | Supply the missing shared details at the bank. |
| Scenario | Account selected at PISP | | Variant is Multi-authorisation Payments | Review the additional approval requirement. |
| Scenario | Account selected at bank | | Variant is Multi-authorisation Payments | Select the debit account after authentication, then review the approval requirement. |
| Scenario | Complete order without supplementary information | | Variant is Multi-authorisation Payments | Go directly to the pending approval status after authentication. |
| Scenario | Yes then submit | | Variant is Confirmation of Funds for PISPs | Submit after a positive check. |
| Scenario | No then stop | | Variant is Confirmation of Funds for PISPs | Do not submit after a negative check. |
| Scenario | No then submit | | Variant is Confirmation of Funds for PISPs | Submit after a negative check; the sample submission is rejected. |
| Scenario | Bank provides data | | Variant is Confirmation of Funds for PISPs | Use sufficient bank data to determine coverage. |
| Scenario | No then recheck permitted | | Variant is Confirmation of Funds for PISPs | The bank permits a repeat check and authentication is still valid. |
| Scenario | No then recheck unavailable | | Variant is Confirmation of Funds for PISPs | Authentication expired; do not repeat or submit. |
| Scenario | Refund possible | | Variant is Payment Refunds | Show the separate refund-details choice. |
| Scenario | Refund not realistically possible | | Variant is Payment Refunds | Do not request refund details. |
| Scenario | Not applicable | | Variant is International Payments | Use the quote and payment-details options instead. |
| Term | Fixed term | Yes | Variant is Standing Orders | Set up three monthly payments. |
| Term | Ongoing | | Variant is Standing Orders | Do not specify an end date. |
| Term | Not applicable | | Variant is not Standing Orders | |
| Bank quote | Indicative rate | Yes | Variant is International Payments | Show an estimated exchange rate and debit amount. |
| Bank quote | Firm quote | | Variant is International Payments | Show a firm exchange rate and debit amount. |
| Bank quote | Not applicable | | Variant is not International Payments | |
| Payment details | Complete | Yes | Variant is International Payments | Use the supplied beneficiary address. |
| Payment details | Missing beneficiary address | | Variant is International Payments | Supply a sample address before authentication. |
| Payment details | Not applicable | | Variant is not International Payments | |
| Refund permission | Allow | Yes | Variant is Payment Refunds and Scenario is Refund possible | Allow sharing details for a possible refund. |
| Refund permission | Decline | | Variant is Payment Refunds and Scenario is Refund possible | Pay without sharing refund details. |
| Refund permission | Not applicable | | Scenario is not Refund possible | No refund-details choice applies. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Redirect to bank | Continue | Payer route is Choose at bank | Choose account before authentication |
| Redirect to bank | Continue | Payment details is Missing beneficiary address | Complete beneficiary details |
| Authenticate | Authenticate | Scenario is Authentication fails | Authentication failed |
| Authenticate | Authenticate | Variant is Account Selection at ASPSP or Payment Refunds | Choose debit account |
| Authenticate | Authenticate | Scenario is Bulk missing debit account or Account selected at bank | Choose debit account |
| Authenticate | Authenticate | Scenario is Supplementary information required | Review overdraft warning |
| Authenticate | Authenticate | Scenario is Bank proposes a different date or Different execution date | Review changed date |
| Authenticate | Authenticate | Variant is International Payments | Review bank quote |
| Authenticate | Authenticate | Scenario is Batch missing shared scheme and date | Complete batch details |
| Authenticate | Authenticate | Scenario is Complete bulk or Complete batch or Account selected at PISP | Review bank instruction |
| Choose debit account | Confirm debit account | Scenario is Bulk missing debit account or Account selected at bank | Review bank instruction |
| Choose debit account | Continue | Variant is Payment Refunds | Confirm payment at bank |
| Return to provider | Continue | Variant is Confirmation of Funds for PISPs | Request sample funds check |
| Return to provider | Continue | Variant is Multi-authorisation Payments | Approval pending |
| Funds check result | Continue to sample initiation outcome | Scenario is No then submit | Payment rejected |

## Screen: Review at provider

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Review at provider |
| Source | Illustrative variation |
| Back allowed | No |

**Review note:** This combined screen illustrates existing guidance; it does not introduce new requirements. Roundel 8 points to the published domestic payment consent guidance, roundel 13 to consent before staging a funds-check payment, and roundel 6 to separate refund permission where a refund is realistically possible. See the [Combined PIS roundel reference](/docs/combined-pis#ceg-checklist-requirements--cx-considerations) for the source links.

| Element          | Text                                                                                                                                      | Roundel | Goes to          | Show when                                                                                                                   |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Title            | Review your payment                                                                                                                       | 8       |                  | Variant is Account Selection at PISP or Account Selection at ASPSP                                                          |
| Title            | Review your scheduled payment                                                                                                             |         |                  | Variant is Scheduled Payments                                                                                               |
| Title            | Review your standing order                                                                                                                |         |                  | Variant is Standing Orders                                                                                                  |
| Title            | Review your euro payment                                                                                                                  |         |                  | Variant is International Payments                                                                                           |
| Title            | Review and consent to the payment instructions                                                                                            |         |                  | Variant is Bulk or Batch Payments                                                                                           |
| Title            | Review your payment and give consent                                                                                                      |         |                  | Variant is Multi-authorisation Payments                                                                                     |
| Title            | Review and consent to your payment                                                                                                        | 13      |                  | Variant is Confirmation of Funds for PISPs                                                                                  |
| Title            | Review your payment                                                                                                                       |         |                  | Variant is Payment Refunds                                                                                                  |
| Data row         | Amount — GBP 24.50                                                                                                                        |         |                  | Variant is Account Selection at PISP or Account Selection at ASPSP or Scheduled Payments                                    |
| Data row         | Amount — GBP 48.00                                                                                                                        |         |                  | Variant is Confirmation of Funds for PISPs or Payment Refunds                                                               |
| Data row         | Payee — Example Energy                                                                                                                    |         |                  | Variant is Account Selection at PISP or Account Selection at ASPSP or Scheduled Payments or Confirmation of Funds for PISPs |
| Data row         | Payee account — 00-00-00 / 00000000 (demo only)                                                                                           |         |                  | Variant is Confirmation of Funds for PISPs                                                                                  |
| Data row         | Pay from — \[ASPSP] current account ending 1234                                                                                           |         |                  | Payer route is Saved account                                                                                                |
| Data row         | Pay from — \[ASPSP] current account ending 1234                                                                                           |         |                  | Variant is Scheduled Payments                                                                                               |
| Data row         | Pay from — \[ASPSP] current account ending 5678                                                                                           |         |                  | Payer route is Enter sample account                                                                                         |
| Bank list        | Global Bank; Safe Bank                                                                                                                    |         |                  | Variant is Account Selection at ASPSP                                                                                       |
| Data row         | Reference — BILL-1042                                                                                                                     |         |                  | Variant is Account Selection at PISP or Account Selection at ASPSP or Scheduled Payments or Confirmation of Funds for PISPs |
| Text             | We’ll send you to \[ASPSP] to authenticate this payment.                                                                                  |         |                  | Payer route is Saved account or Enter sample account                                                                        |
| Text             | You’ll choose the account to pay from at \[ASPSP]. This variation does not send a complete order with the payer account already selected. |         |                  | Payer route is Choose at bank                                                                                               |
| Text             | We’ll send you to your chosen bank to authenticate and select the account to pay from.                                                    |         |                  | Variant is Account Selection at ASPSP                                                                                       |
| Data row         | Expected execution date — 15 June 2027                                                                                                    | 18      |                  | Variant is Scheduled Payments                                                                                               |
| Text             | We’ll send you to \[ASPSP] to complete the setup.                                                                                         |         |                  | Variant is Scheduled Payments                                                                                               |
| Data row         | Payee — Example Arts Club                                                                                                                 |         |                  | Variant is Standing Orders                                                                                                  |
| Data row         | Payee account — 00-00-00 / 00000000                                                                                                       |         |                  | Variant is Standing Orders                                                                                                  |
| Data row         | Payment reference — CLUB-1042                                                                                                             |         |                  | Variant is Standing Orders                                                                                                  |
| Data row         | Pay from — \[ASPSP] current account ending 1234                                                                                           |         |                  | Variant is Standing Orders                                                                                                  |
| Data row         | First payment — GBP 25.00 on 15 September 2027                                                                                            | 18      |                  | Variant is Standing Orders                                                                                                  |
| Data row         | Recurring payment — GBP 30.00 monthly on the 15th                                                                                         |         |                  | Variant is Standing Orders                                                                                                  |
| Data row         | Term — 3 payments                                                                                                                         |         |                  | Term is Fixed term                                                                                                          |
| Data row         | Term — No end date                                                                                                                        |         |                  | Term is Ongoing                                                                                                             |
| Text             | We’ll send you to \[ASPSP] to complete setup.                                                                                             |         |                  | Variant is Standing Orders                                                                                                  |
| Data row         | Amount and destination — EUR 100.00 to France                                                                                             |         |                  | Variant is International Payments                                                                                           |
| Data row         | Route and priority — SEPA, standard                                                                                                       |         |                  | Variant is International Payments                                                                                           |
| Data row         | Payee — Example Atelier                                                                                                                   |         |                  | Variant is International Payments                                                                                           |
| Data row         | Payee IBAN — FR76 0000 0000 0000 0000 0000 000 (demo only)                                                                                |         |                  | Variant is International Payments                                                                                           |
| Data row         | Reference — INV-1042                                                                                                                      |         |                  | Variant is International Payments                                                                                           |
| Data row         | Pay from — \[ASPSP] GBP current account ending 1234                                                                                       |         |                  | Variant is International Payments                                                                                           |
| Data row         | Indicative exchange rate — GBP 1 = EUR 1.20                                                                                               |         |                  | Variant is International Payments                                                                                           |
| Data row         | Beneficiary address — 10 Example Street, Paris, France                                                                                    |         |                  | Payment details is Complete                                                                                                 |
| Text             | Your bank needs the beneficiary address before you can authenticate.                                                                      |         |                  | Payment details is Missing beneficiary address                                                                              |
| Text             | We’ll send you to \[ASPSP] to review the exchange rate and charges before you commit.                                                     |         |                  | Variant is International Payments                                                                                           |
| Data row         | File reference — SUPPLIERS-1042                                                                                                           |         |                  | Variant is Bulk or Batch Payments                                                                                           |
| Data row         | Total and count — GBP 300.00 across 2 payments                                                                                            |         |                  | Variant is Bulk or Batch Payments                                                                                           |
| Data row         | Debit account — \[ASPSP] account ending 1234                                                                                              |         |                  | Scenario is Complete bulk                                                                                                   |
| Data row         | Debit account — choose at \[ASPSP]                                                                                                        |         |                  | Scenario is Bulk missing debit account                                                                                      |
| Data row         | Debit accounts — \[ASPSP] accounts ending 1234 and 5678                                                                                   |         |                  | Scenario is Complete batch or Batch missing shared scheme and date                                                          |
| Data row         | Scheme and date — Faster Payments; 15 June 2027 for both                                                                                  |         |                  | Scenario is Complete bulk or Bulk missing debit account                                                                     |
| Data row         | Scheme and dates — Faster Payments; 15 and 16 June 2027                                                                                   |         |                  | Scenario is Complete batch                                                                                                  |
| Data row         | Scheme and date — choose shared values at \[ASPSP]                                                                                        |         |                  | Scenario is Batch missing shared scheme and date                                                                            |
| Text             | We’ll send you to \[ASPSP] to review and approve the instructions.                                                                        |         |                  | Variant is Bulk or Batch Payments                                                                                           |
| Data row         | Amount — GBP 480.00                                                                                                                       |         |                  | Variant is Multi-authorisation Payments                                                                                     |
| Data row         | Payee — Example Supplies                                                                                                                  |         |                  | Variant is Multi-authorisation Payments or Payment Refunds                                                                  |
| Data row         | Payee account — 00-00-00 / 00000000 (demo only)                                                                                           |         |                  | Variant is Multi-authorisation Payments                                                                                     |
| Data row         | Reference — INV-1042                                                                                                                      |         |                  | Variant is Multi-authorisation Payments                                                                                     |
| Data row         | Debit account — \[ASPSP] business account ending 1234                                                                                     |         |                  | Scenario is Account selected at PISP or Complete order without supplementary information                                    |
| Data row         | Debit account — choose at \[ASPSP]                                                                                                        |         |                  | Scenario is Account selected at bank                                                                                        |
| Text             | We’ll send you to \[ASPSP] to complete this step.                                                                                         |         |                  | Variant is Multi-authorisation Payments                                                                                     |
| Account list     | \[ASPSP] current account — ending 1234                                                                                                    |         |                  | Variant is Confirmation of Funds for PISPs                                                                                  |
| Text             | When you give consent, we’ll stage the payment with \[ASPSP] and send you there to authenticate.                                          |         |                  | Variant is Confirmation of Funds for PISPs                                                                                  |
| Data row         | Payment reference — ORDER-1042                                                                                                            |         |                  | Variant is Payment Refunds                                                                                                  |
| Text             | You’ll choose the account to pay from at \[ASPSP].                                                                                        |         |                  | Variant is Payment Refunds                                                                                                  |
| Text             | If you give permission, we’ll ask \[ASPSP] for the sort code and account number of the account you pay from.                              | 6       |                  | Scenario is Refund possible                                                                                                 |
| Text             | If you request a refund later, we may use these details or share them with Example Supplies so the refund can be sent to that account.    |         |                  | Scenario is Refund possible                                                                                                 |
| Secondary button | Cancel                                                                                                                                    |         | Cancelled        |                                                                                                                             |
| Button           | Agree to pay and allow the refund-details request                                                                                         |         | Redirect to bank | Refund permission is Allow                                                                                                  |
| Button           | Agree to pay without allowing the refund-details request                                                                                  |         | Redirect to bank | Refund permission is Decline                                                                                                |
| Button           | Agree and go to \[ASPSP]                                                                                                                  |         | Redirect to bank | Variant is not Account Selection at ASPSP or Payment Refunds                                                                |
| Button           | Agree and go to your bank                                                                                                                 |         | Redirect to bank | Variant is Account Selection at ASPSP                                                                                       |
| Button           | Agree to pay and go to \[ASPSP]                                                                                                           |         | Redirect to bank | Scenario is Refund not realistically possible                                                                               |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | 9 | | Variant is Account Selection at PISP or Account Selection at ASPSP |
| Title | Taking you to [ASPSP] | 14 | | Variant is Confirmation of Funds for PISPs |
| Title | Taking you to [ASPSP] | | | Variant is not Account Selection at PISP or Account Selection at ASPSP or Confirmation of Funds for PISPs |
| Text | Choose the account to pay from and authenticate with your bank. | | | Payer route is Choose at bank |
| Text | You’ll authenticate the payment with your bank. | | | Variant is Account Selection at PISP and Payer route is not Choose at bank |
| Button | Continue to simulate the redirect | | Authenticate | |

## Screen: Choose account before authentication

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose the account to pay from | | |
| Account list | Current account — ending 9012 | | |
| Button | Continue to authentication | | Authenticate |

## Screen: Complete beneficiary details

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Source | Illustrative variation |

| Element          | Text                                                                                              | Roundel | Goes to      |
| ---------------- | ------------------------------------------------------------------------------------------------- | ------- | ------------ |
| Title            | Add the beneficiary address                                                                       |         |              |
| Text             | The bank needs the payee’s address to complete this example payment. Do not enter a real address. |         |              |
| Data row         | Sample address — 10 Example Street, Paris, France                                                 |         |              |
| Secondary button | Cancel                                                                                            |         | Cancelled    |
| Button           | Use the sample address                                                                            |         | Authenticate |

## Screen: Authenticate

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Authenticate your payment | | | Variant is Account Selection at PISP |
| Title | Authenticate with [ASPSP] | | | Variant is not Account Selection at PISP |
| Text | Pay GBP 24.50 to Example Energy. | | | Variant is Account Selection at PISP |
| Text | Authenticating will make this payment. | | | Variant is Account Selection at PISP and Scenario is not Supplementary information required |
| Text | After authenticating, you’ll review an overdraft warning before deciding whether to proceed. | | | Scenario is Supplementary information required |
| Data row | Payment — GBP 24.50 to Example Energy | | | Variant is Account Selection at ASPSP |
| Text | Schedule GBP 24.50 to Example Energy. | | | Variant is Scheduled Payments |
| Data row | Payee — Example Arts Club | | | Scenario is Dates unchanged |
| Data row | Payment reference — CLUB-1042 | | | Variant is Standing Orders |
| Data row | Pay from — [ASPSP] current account ending 1234 | | | Variant is Standing Orders |
| Data row | First payment — GBP 25.00 on 15 September 2027 | | | Variant is Standing Orders |
| Data row | Recurring payment — GBP 30.00 monthly on the 15th | | | Variant is Standing Orders |
| Data row | Term — 3 payments | | | Term is Fixed term |
| Data row | Term — No end date | | | Term is Ongoing |
| Text | Send EUR 100.00 to Example Atelier. | | | Variant is International Payments |
| Text | Pay GBP 480.00 to Example Supplies. | | | Variant is Multi-authorisation Payments |
| Text | Pay GBP 48.00 to Example Energy. | | | Variant is Confirmation of Funds for PISPs |
| Biometric | Simulated strong customer authentication. Don’t enter any real credentials. | 10 | | Variant is Account Selection at PISP and Payer route is not Choose at bank |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 15 | | Variant is Confirmation of Funds for PISPs |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | | | Variant is not Account Selection at PISP or Confirmation of Funds for PISPs |
| Biometric | Simulated strong customer authentication. Don’t enter any real credentials. | | | Variant is Account Selection at PISP and Payer route is Choose at bank |
| Text | Authenticate to continue. You’ll choose the account and submit the payment next. | | | Variant is Account Selection at ASPSP |
| Button | Authenticate | | Return to provider | |

## Screen: Choose debit account

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element          | Text                                                                     | Roundel | Goes to            | Show when                               |
| ---------------- | ------------------------------------------------------------------------ | ------- | ------------------ | --------------------------------------- |
| Title            | Confirm payment account                                                  | 17      |                    | Variant is Account Selection at ASPSP   |
| Title            | Choose the account for both bulk payments                                |         |                    | Scenario is Bulk missing debit account  |
| Title            | Choose the debit account                                                 |         |                    | Variant is Multi-authorisation Payments |
| Title            | Choose the account to pay from                                           |         |                    | Variant is Payment Refunds              |
| Data row         | Amount — GBP 24.50                                                       |         |                    | Variant is Account Selection at ASPSP   |
| Data row         | Payee — Example Energy                                                   |         |                    | Variant is Account Selection at ASPSP   |
| Data row         | Payee account — Demo account ending 9876                                 |         |                    | Variant is Account Selection at ASPSP   |
| Data row         | Reference — BILL-1042                                                    |         |                    | Variant is Account Selection at ASPSP   |
| Data row         | Payment — GBP 48.00 to Example Supplies                                  |         |                    | Variant is Payment Refunds              |
| Account list     | Current account — ending 1234                                            |         |                    | Variant is Account Selection at ASPSP   |
| Account list     | \[ASPSP] current account — ending 1234                                   |         |                    | Variant is Payment Refunds              |
| Account list     | \[ASPSP] business account — ending 1234                                  |         |                    | Variant is Bulk or Batch Payments       |
| Account list     | \[ASPSP] business account — ending 1234                                  |         |                    | Variant is Multi-authorisation Payments |
| Text             | Select the account to pay from. Selecting Proceed will make the payment. |         |                    | Variant is Account Selection at ASPSP   |
| Secondary button | Cancel                                                                   |         | Cancelled          |                                         |
| Button           | Proceed                                                                  |         | Return to provider | Variant is Account Selection at ASPSP   |
| Button           | Confirm debit account                                                    |         | Return to provider | Variant is Bulk or Batch Payments       |
| Button           | Confirm debit account                                                    |         | Return to provider | Variant is Multi-authorisation Payments |
| Button           | Continue to payment confirmation                                         |         | Return to provider | Variant is Payment Refunds              |

## Screen: Confirm payment at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |

| Element          | Text                                            | Roundel | Goes to            |
| ---------------- | ----------------------------------------------- | ------- | ------------------ |
| Title            | Confirm your payment                            |         |                    |
| Data row         | Payment — GBP 48.00 to Example Supplies         |         |                    |
| Data row         | Pay from — \[ASPSP] current account ending 1234 |         |                    |
| Secondary Button | Cancel                                          |         | Cancelled          |
| Button           | Confirm payment                                 |         | Return to provider |

## Screen: Review overdraft warning

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element          | Text                                                                                       | Roundel | Goes to            |
| ---------------- | ------------------------------------------------------------------------------------------ | ------- | ------------------ |
| Title            | Review your overdraft warning                                                              | 1       |                    |
| Warning notice   | This payment would take your account into overdraft.                                       |         |                    |
| Data row         | Amount — GBP 24.50                                                                         |         |                    |
| Data row         | Payee — Example Energy                                                                     |         |                    |
| Data row         | Payment reference — BILL-1042                                                              |         |                    |
| Text             | Select Proceed to make this payment, or Cancel to return to \[TPP name] without making it. |         |                    |
| Secondary Button | Cancel                                                                                     |         | Cancelled          |
| Button           | Proceed                                                                                    |         | Return to provider |

## Screen: Review changed date

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element          | Text                                                                                                                   | Roundel | Goes to            | Show when                     |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------- | ------- | ------------------ | ----------------------------- |
| Title            | Review a change to your execution date                                                                                 | 2       |                    | Variant is Scheduled Payments |
| Title            | Review the October execution date                                                                                      | 2       |                    | Variant is Standing Orders    |
| Data row         | Amount — GBP 24.50                                                                                                     |         |                    | Variant is Scheduled Payments |
| Data row         | Payee — Example Energy                                                                                                 |         |                    | Variant is Scheduled Payments |
| Data row         | Requested date — 15 June 2027                                                                                          |         |                    | Variant is Scheduled Payments |
| Data row         | Date the bank will use — 16 June 2027                                                                                  |         |                    | Variant is Scheduled Payments |
| Notice           | In this example, the bank cannot execute the payment on the requested date and offers the next available date instead. |         |                    | Variant is Scheduled Payments |
| Text             | Select Proceed to commit the payment for 16 June 2027. Select Cancel to return without scheduling it.                  |         |                    | Variant is Scheduled Payments |
| Data row         | Payee — Example Arts Club                                                                                              |         |                    | Variant is Standing Orders    |
| Data row         | Payment reference — CLUB-1042                                                                                          |         |                    | Variant is Standing Orders    |
| Data row         | Pay from — \[ASPSP] current account ending 1234                                                                        |         |                    | Variant is Standing Orders    |
| Data row         | First payment — GBP 25.00 on 15 September 2027                                                                         |         |                    | Variant is Standing Orders    |
| Data row         | Recurring payment — GBP 30.00 monthly on the 15th                                                                      |         |                    | Variant is Standing Orders    |
| Data row         | Term — 3 payments                                                                                                      |         |                    | Term is Fixed term            |
| Data row         | Term — No end date                                                                                                     |         |                    | Term is Ongoing               |
| Data row         | Scheduled October date — 15 October 2027                                                                               |         |                    | Variant is Standing Orders    |
| Data row         | Date the bank will use — 18 October 2027                                                                               |         |                    | Variant is Standing Orders    |
| Notice           | The bank will use a different date for the October payment only. The recurring schedule does not change.               |         |                    | Variant is Standing Orders    |
| Text             | Select Proceed to commit to setting up this standing order, or Cancel to return without setting it up.                 |         |                    | Variant is Standing Orders    |
| Secondary Button | Cancel                                                                                                                 |         | Cancelled          |                               |
| Button           | Proceed                                                                                                                |         | Return to provider |                               |

## Screen: Review bank quote

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element          | Text                                                                                                         | Roundel | Goes to            | Show when                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------ | ------- | ------------------ | ---------------------------------------------- |
| Title            | Check the exchange rate and charges                                                                          | 3       |                    |                                                |
| Data row         | Payment — EUR 100.00 to Example Atelier, France                                                              |         |                    |                                                |
| Data row         | Beneficiary address — 10 Example Street, Paris, France                                                       |         |                    | Payment details is Missing beneficiary address |
| Data row         | Indicative exchange rate — GBP 1 = EUR 1.20; final rate may differ                                           |         |                    | Bank quote is Indicative rate                  |
| Data row         | Firm exchange rate — GBP 1 = EUR 1.25; valid for 60 seconds from quote display (illustrative, no live timer) |         |                    | Bank quote is Firm quote                       |
| Data row         | Bank charge — GBP 2.00                                                                                       |         |                    |                                                |
| Data row         | Estimated total debit including charge — GBP 85.33                                                           |         |                    | Bank quote is Indicative rate                  |
| Data row         | Total debit including charge — GBP 82.00                                                                     |         |                    | Bank quote is Firm quote                       |
| Text             | Select Proceed to commit to the payment. Select Cancel to return without submitting it.                      |         |                    |                                                |
| Secondary Button | Cancel                                                                                                       |         | Cancelled          |                                                |
| Button           | Proceed                                                                                                      |         | Return to provider |                                                |

## Screen: Complete batch details

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |

| Element          | Text                                                                             | Roundel | Goes to                 |
| ---------------- | -------------------------------------------------------------------------------- | ------- | ----------------------- |
| Title            | Supply one scheme and date for all batch payments                                |         |                         |
| Data row         | Sample scheme — Faster Payments                                                  |         |                         |
| Data row         | Sample requested date — 15 June 2027                                             |         |                         |
| Text             | These values apply to both payments. The debit accounts are already in the file. |         |                         |
| Secondary button | Cancel                                                                           |         | Cancelled               |
| Button           | Use these shared details                                                         |         | Review bank instruction |

## Screen: Review bank instruction

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element          | Text                                                                                                         | Roundel | Goes to            | Show when                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------ | ------- | ------------------ | ------------------------------------------------------------------ |
| Title            | Review the payment instructions                                                                              | 4       |                    | Variant is Bulk or Batch Payments                                  |
| Title            | Review the payment before you proceed                                                                        | 4       |                    | Variant is Multi-authorisation Payments                            |
| Data row         | File reference — SUPPLIERS-1042                                                                              |         |                    | Variant is Bulk or Batch Payments                                  |
| Data row         | Total and count — GBP 300.00 across 2 payments                                                               |         |                    | Variant is Bulk or Batch Payments                                  |
| Data row         | Debit account — ending 1234; from the file                                                                   |         |                    | Scenario is Complete bulk                                          |
| Data row         | Debit account — ending 1234; selected at the bank                                                            |         |                    | Scenario is Bulk missing debit account                             |
| Data row         | Debit accounts — ending 1234 and 5678; from the file                                                         |         |                    | Scenario is Complete batch or Batch missing shared scheme and date |
| Data row         | Payment 1 — GBP 100.00 to Example Supplies; Faster Payments; 15 June 2027; account ending 1234               |         |                    | Variant is Bulk or Batch Payments                                  |
| Data row         | Payment 2 — GBP 200.00 to Example Studio; Faster Payments; 15 June 2027; account ending 1234                 |         |                    | Scenario is Complete bulk or Bulk missing debit account            |
| Data row         | Payment 2 — GBP 200.00 to Example Studio; Faster Payments; 16 June 2027; account ending 5678                 |         |                    | Scenario is Complete batch                                         |
| Data row         | Payment 2 — GBP 200.00 to Example Studio; Faster Payments; 15 June 2027; account ending 5678                 |         |                    | Scenario is Batch missing shared scheme and date                   |
| Text             | In this example, expected execution dates match the requested dates for each payment.                        |         |                    | Variant is Bulk or Batch Payments                                  |
| Text             | Select Proceed to commit to both payments. Select Cancel to return without submitting either.                |         |                    | Variant is Bulk or Batch Payments                                  |
| Notice           | This payment needs two approvals before it can execute.                                                      |         |                    | Variant is Multi-authorisation Payments                            |
| Data row         | Payment — GBP 480.00 to Example Supplies                                                                     |         |                    | Variant is Multi-authorisation Payments                            |
| Data row         | Debit account — business account ending 1234                                                                 |         |                    | Variant is Multi-authorisation Payments                            |
| Data row         | Payee account — 00-00-00 / 00000000 (demo only)                                                              |         |                    | Variant is Multi-authorisation Payments                            |
| Data row         | Reference — INV-1042                                                                                         |         |                    | Variant is Multi-authorisation Payments                            |
| Data row         | Required signatories — Alex Morgan and Sam Patel (sample signatories)                                        |         |                    | Variant is Multi-authorisation Payments                            |
| Text             | Select Proceed to submit the instruction for further approval. Select Cancel to leave without submitting it. |         |                    | Variant is Multi-authorisation Payments                            |
| Secondary Button | Cancel                                                                                                       |         | Cancelled          |                                                                    |
| Button           | Proceed                                                                                                      |         | Return to provider |                                                                    |

## Screen: Return to provider

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Return to provider |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 11 | | Variant is Account Selection at PISP or Account Selection at ASPSP |
| Title | Returning you to [TPP name] | 16 | | Variant is Confirmation of Funds for PISPs |
| Title | Returning you to [TPP name] | | | Variant is not Account Selection at PISP or Account Selection at ASPSP or Confirmation of Funds for PISPs |
| Text | Authentication is complete. There’s nothing else to confirm at [ASPSP]. | | | Variant is Account Selection at PISP |
| Text | In this simulation, the payment initiation response includes the routing details of the account debited, because refund permission was granted. | | | Refund permission is Allow |
| Button | Continue to simulate the automatic return | | Payment result | Variant is Account Selection at PISP or Scheduled Payments |
| Button | Continue to simulate the return | | Payment result | Variant is not Account Selection at PISP or Scheduled Payments |

## Screen: Request sample funds check

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Check funds for the staged payment | 5 | |
| Text | The bank has authenticated the customer. The PISP can now check funds for the staged GBP 48.00 payment. | | |
| Button | Check sample funds | | Funds check result |

## Screen: Funds check result

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Funds available at the time of the check | 5 | | Scenario is Yes then submit |
| Title | Insufficient funds at the time of the check | 5 | | Scenario is No then stop or No then submit |
| Title | PISP determines availability from bank data | 5 | | Scenario is Bank provides data |
| Title | Insufficient funds; another check is possible | 5 | | Scenario is No then recheck permitted |
| Title | Insufficient funds; no repeat check | 5 | | Scenario is No then recheck unavailable |
| Data row | Direct response from bank — Yes | 19 | | Scenario is Yes then submit |
| Data row | Direct response from bank — No | 19 | | Scenario is No then stop or No then submit |
| Data row | First bank response — No | 19 | | Scenario is No then recheck permitted |
| Data row | Bank response — No | 19 | | Scenario is No then recheck unavailable |
| Text | The bank cannot adequately answer Yes or No directly. It provides the information the PISP needs to determine funds availability. | 20 | | Scenario is Bank provides data |
| Data row | PISP determination — Sufficient funds at the time of the check | | | Scenario is Bank provides data |
| Text | The PISP can submit the instruction. | | | Scenario is Bank provides data |
| Text | The PISP can submit the instruction. The check does not guarantee execution. | | | Scenario is Yes then submit |
| Text | In this scenario, the PISP stops without submitting the payment. | | | Scenario is No then stop |
| Text | In this scenario, the PISP submits despite the No. The bank’s initiation response is separate. | | | Scenario is No then submit |
| Text | The bank permits repeat checks and the authorisation is still valid in this example. | | | Scenario is No then recheck permitted |
| Text | The authorisation has expired. Although the bank permits repeat checks, the PISP cannot repeat this check. | | | Scenario is No then recheck unavailable |
| Button | Simulate PISP submission | | Payment result | Scenario is Yes then submit or Bank provides data |
| Button | Continue to sample initiation outcome | | Payment result | Scenario is No then submit |
| Button | Continue to sample initiation outcome | | Not submitted | Scenario is No then stop or No then recheck unavailable |
| Button | Simulate repeat check | | Repeat funds check | Scenario is No then recheck permitted |

## Screen: Repeat funds check

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Funds available at the time of the check | 5 | |
| Data row | Second bank response — Yes | 19 | |
| Text | The PISP can submit the instruction. The check does not guarantee execution. | | |
| Button | Simulate PISP submission | | Payment result |

## Screen: Approval pending

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment submitted, awaiting approvals | 4 | |
| Data row | Payment ID — DEMO-MA-1042 | | |
| Data row | Approvals received — 1 of 2 | | |
| Data row | Status last updated — 15 June 2027, 10:00 BST | | |
| Data row | Approval deadline — 16 June 2027, 17:00 BST | | |
| Data row | Execution status — Not executed | | |
| Button | View sample status update | | Payment result |

## Screen: Payment result

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Success |
| Outcome summary | The instruction reached the displayed sample status. Execution and settlement are not confirmed. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment scheduled | 21 | | Variant is Scheduled Payments |
| Data row | Payment ID — DEMO-PAY-1042 | | | Variant is Scheduled Payments |
| Data row | Expected execution date — 15 June 2027 | | | Scenario is Requested date available |
| Data row | Expected execution date — 16 June 2027 | | | Scenario is Bank proposes a different date |
| Data row | Latest status — Scheduled, not executed | | | Variant is Scheduled Payments |
| Text | To change or cancel this scheduled payment, use [ASPSP]’s own online banking channel if it supports the action. | | | Variant is Scheduled Payments |
| Title | Standing order set up | 21 | | Variant is Standing Orders |
| Data row | First expected payment — GBP 25.00 on 15 September 2027 | | | Variant is Standing Orders |
| Data row | Recurring payment — GBP 30.00 monthly on the 15th | | | Variant is Standing Orders |
| Data row | Term — 3 payments | | | Term is Fixed term |
| Data row | Term — No end date | | | Term is Ongoing |
| Data row | October payment expected on — 18 October 2027 | | | Scenario is Different execution date |
| Text | To amend or cancel this standing order, use [ASPSP]’s own online banking channel where supported. | | | Variant is Standing Orders |
| Data row | Latest status — Standing order set up; first payment not yet executed | | | Variant is Standing Orders |
| Title | Payment instructions submitted | | | Variant is Bulk or Batch Payments |
| Data row | File reference — SUPPLIERS-1042 | | | Variant is Bulk or Batch Payments |
| Data row | Latest bank status — Accepted for processing; settlement not confirmed | | | Variant is Bulk or Batch Payments |
| Title | All required approvals received | | | Variant is Multi-authorisation Payments |
| Data row | Payment ID — DEMO-MA-1042 | | | Variant is Multi-authorisation Payments |
| Data row | Approvals received — 2 of 2 | | | Variant is Multi-authorisation Payments |
| Data row | Status last updated — 15 June 2027, 14:30 BST | | | Variant is Multi-authorisation Payments |
| Data row | Execution status — Not yet confirmed by the bank | | | Variant is Multi-authorisation Payments |
| Title | Payment initiated | 12 | | Variant is Account Selection at PISP or Account Selection at ASPSP |
| Data row | Amount — GBP 24.50 | | | Variant is Account Selection at PISP |
| Data row | Payee — Example Energy | | | Variant is Account Selection at PISP |
| Data row | Payment ID — DEMO-PAY-1042 | | | Variant is Account Selection at PISP or Account Selection at ASPSP |
| Data row | Latest status — Execution not yet confirmed | | | Variant is Account Selection at PISP or Account Selection at ASPSP |
| Small print | This simulation does not request later status updates. | | | Variant is Account Selection at PISP |
| Small print | This simulation does not fetch later status updates. | | | Variant is Account Selection at ASPSP |
| Title | Payment submitted | | | Variant is International Payments |
| Data row | Payment ID — DEMO-INT-1042 | | | Variant is International Payments |
| Data row | Actual exchange rate reported by the bank — GBP 1 = EUR 1.25 | | | Variant is International Payments |
| Data row | Total debit including GBP 2.00 charge — GBP 82.00 | | | Variant is International Payments |
| Data row | Latest bank status — Accepted for processing; not confirmed settled | | | Variant is International Payments |
| Title | Payment initiation accepted | | | Variant is Confirmation of Funds for PISPs |
| Data row | Latest funds check — Sufficient at the time of the check | | | Variant is Confirmation of Funds for PISPs |
| Data row | Initiation status — Accepted for processing | | | Variant is Confirmation of Funds for PISPs |
| Data row | Execution status — Not confirmed | | | Variant is Confirmation of Funds for PISPs |
| Title | Original payment submitted | | | Variant is Payment Refunds |
| Data row | Payment reference — ORDER-1042 | | | Variant is Payment Refunds |
| Text | We received the routing details for the account you paid from (ending 1234) so they can be used if you request a refund. | 7 | | Refund permission is Allow |
| Text | In a live journey, we keep the details securely and only as long as needed for the refund purpose. | | | Refund permission is Allow |
| Text | We did not request or receive routing details for refunds through this checkout. | 7 | | Variant is Payment Refunds and Refund permission is not Allow |
| Data row | Refund status — No refund issued | | | Variant is Payment Refunds |
| Text | Where the service you requested includes saving payer details and you supplied those details, you can choose whether the PISP saves them. The controls below demonstrate that optional choice; they do not store data. | | | Payer route is Saved account or Enter sample account |
| Text | You can choose whether we save the account details you supplied for future payments in this service. | | | Variant is International Payments |
| Text | Choose whether to save the account details for future payments in this service. Your choice does not affect payment approval. | | | Scenario is Account selected at PISP or Complete order without supplementary information |
| Secondary button | Simulate saving payer account details | | Saving simulated | Payer route is Saved account or Enter sample account |
| Secondary button | Agree to save details | | Saving simulated | Variant is International Payments |
| Secondary button | Agree to save sample details | | Saving simulated | Scenario is Account selected at PISP or Complete order without supplementary information |
| Link | Finish without saving | | Continued without saving | Variant is International Payments |
| Link | Continue without saving | | Continued without saving | Payer route is Saved account or Enter sample account |
| Link | Continue without saving | | Continued without saving | Scenario is Account selected at PISP or Complete order without supplementary information |
| Button | Start again | | Restart | |

## Screen: Saving simulated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Success |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Saving simulated | | | Variant is Account Selection at PISP |
| Title | Account details saved in this simulation | | | Variant is International Payments or Multi-authorisation Payments |
| Text | No details were stored. | | | |
| Button | Start again | | Restart | |

## Screen: Continued without saving

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Success |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Finished without saving account details | | | Variant is International Payments |
| Title | Continued without saving | | | Variant is not International Payments |
| Text | No details were stored. | | | |
| Button | Start again | | Restart | |

## Screen: Cancelled

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Cancelled |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment cancelled | | | Variant is Account Selection at PISP or Account Selection at ASPSP or Payment Refunds |
| Title | Payment not scheduled | | | Variant is Scheduled Payments |
| Title | Standing order not set up | | | Variant is Standing Orders |
| Title | Payment not submitted | | | Variant is International Payments or Multi-authorisation Payments or Confirmation of Funds for PISPs |
| Title | Payment instructions not submitted | | | Variant is Bulk or Batch Payments |
| Text | You cancelled before the instruction was submitted. | | | Variant is not Scheduled Payments and Variant is not Standing Orders and Variant is not Bulk or Batch Payments |
| Text | No payment was scheduled. | | | Variant is Scheduled Payments |
| Text | No standing order was created. | | | Variant is Standing Orders |
| Text | No payment instructions were submitted. | | | Variant is Bulk or Batch Payments |
| Button | Start again | | Restart | |

## Screen: Authentication failed

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Failed |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not initiated | | |
| Text | We couldn’t authenticate this payment with [ASPSP]. | | |
| Button | Start again | | Restart |

## Screen: Not submitted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | The PISP stopped before submitting the payment. The bank did not reject it. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not submitted | | |
| Data row | Funds check — Insufficient funds | | |
| Data row | Initiation status — Not submitted | | |
| Button | Start again | | Restart |

## Screen: Payment rejected

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Rejected |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment initiation rejected | | |
| Data row | Funds check — Insufficient funds | | |
| Data row | Initiation status — Submitted to the bank; rejected | | |
| Button | Start again | | Restart |