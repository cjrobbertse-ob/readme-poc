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
| Choose debit account | Continue | Scenario is Bulk missing debit account or Account selected at bank | Review bank instruction |
| Choose debit account | Continue | Variant is Payment Refunds | Confirm payment at bank |
| Return to provider | Continue | Variant is Confirmation of Funds for PISPs | Request sample funds check |
| Return to provider | Continue | Variant is Multi-authorisation Payments | Approval pending |
| Funds check result | Submit payment | Scenario is No then submit | Payment rejected |

## Screen: Review at provider

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Review at provider |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review your payment instruction | 8 | | Variant is Account Selection at PISP or Account Selection at ASPSP |
| Title | Review your payment instruction | 13 | | Variant is Confirmation of Funds for PISPs |
| Title | Review your payment instruction | | | Variant is not Account Selection at PISP or Account Selection at ASPSP or Confirmation of Funds for PISPs |
| Data row | Payment — GBP 24.50 to Example Energy, BILL-1042 | | | Variant is Account Selection at PISP or Account Selection at ASPSP or Scheduled Payments |
| Data row | Pay from — Current account ending 1234 | | | Payer route is Saved account or Scenario is Account selected at PISP or Complete order without supplementary information |
| Data row | Pay from — Manually entered sample account ending 5678 | | | Payer route is Enter sample account |
| Text | You will choose the debit account at the bank. | | | Payer route is Choose at bank |
| Bank list | Global Bank (checked); Safe Bank | | | Variant is Account Selection at ASPSP |
| Data row | Requested date — 15 June 2027 | 18 | | Variant is Scheduled Payments |
| Data row | Standing order — Example Arts Club, CLUB-1042; GBP 25.00 on 15 September 2027, then GBP 30.00 monthly on the 15th | 18 | | Variant is Standing Orders |
| Data row | Schedule — Three payments | | | Term is Fixed term |
| Data row | Schedule — Ongoing with no end date | | | Term is Ongoing |
| Data row | Payment — EUR 100.00 to Example Atelier in France, standard SEPA, INV-1042 | | | Variant is International Payments |
| Data row | Beneficiary address — 10 Example Street, Paris | | | Payment details is Complete |
| Text | Your bank needs the beneficiary address before you can authenticate. | | | Payment details is Missing beneficiary address |
| Data row | Group SUPPLIERS-1042 — GBP 300.00 across two payments: GBP 100.00 to Example Supplies and GBP 200.00 to Example Studio | | | Variant is Bulk or Batch Payments |
| Data row | Payment — GBP 480.00 to Example Supplies, INV-1042 | | | Variant is Multi-authorisation Payments |
| Data row | Staged payment — GBP 48.00 to Example Energy, BILL-1042 | | | Variant is Confirmation of Funds for PISPs |
| Text | Authenticate the staged instruction at your bank before we check funds. The check does not submit the payment. | | | Variant is Confirmation of Funds for PISPs |
| Data row | Payment — GBP 48.00 to Example Supplies, ORDER-1042 | | | Variant is Payment Refunds |
| Text | You can pay whether or not you let us request account details to route a possible refund. | 6 | | Scenario is Refund possible |
| Button | Agree to pay and allow the refund-details request | | Redirect to bank | Refund permission is Allow |
| Button | Agree to pay without allowing the refund-details request | | Redirect to bank | Refund permission is Decline |
| Button | Agree and go to your bank | | Redirect to bank | Refund permission is Not applicable |
| Secondary button | Cancel | | Cancelled | |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Taking you to your bank | 9 | | Variant is Account Selection at PISP or Account Selection at ASPSP |
| Title | Taking you to your bank | 14 | | Variant is Confirmation of Funds for PISPs |
| Title | Taking you to your bank | | | Variant is not Account Selection at PISP or Account Selection at ASPSP or Confirmation of Funds for PISPs |
| Button | Continue | | Authenticate | |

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

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Supply the beneficiary address | | |
| Data row | Sample address — 10 Example Street, Paris | | |
| Button | Use sample address | | Authenticate |
| Secondary button | Cancel | | Cancelled |

## Screen: Authenticate

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Authenticate at your bank | | | |
| Text | There is no second confirmation at the bank on this complete-order path. | | | Variant is Account Selection at PISP and Scenario is Payment initiated and Payer route is not Choose at bank |
| Text | After authentication, review the overdraft warning before deciding whether to proceed. | | | Scenario is Supplementary information required |
| Biometric | Simulated authentication. Do not enter real credentials. | 10 | | Variant is Account Selection at PISP and Payer route is not Choose at bank |
| Biometric | Simulated authentication. Do not enter real credentials. | 15 | | Variant is Confirmation of Funds for PISPs |
| Biometric | Simulated authentication. Do not enter real credentials. | | | Variant is not Account Selection at PISP or Confirmation of Funds for PISPs |
| Biometric | Simulated authentication. Do not enter real credentials. | | | Variant is Account Selection at PISP and Payer route is Choose at bank |
| Button | Authenticate | | Return to provider | |

## Screen: Choose debit account

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Choose the account to pay from | 17 | | Variant is Account Selection at ASPSP |
| Title | Choose the account to pay from | | | Variant is not Account Selection at ASPSP |
| Account list | Current account — ending 1234 | | | |
| Data row | Pay — GBP 24.50 to Example Energy, BILL-1042 | | | Variant is Account Selection at ASPSP |
| Button | Proceed | | Return to provider | Variant is Account Selection at ASPSP |
| Button | Continue | | Return to provider | Variant is not Account Selection at ASPSP |
| Button | Cancel | | Cancelled | |

## Screen: Confirm payment at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Confirm your payment | | |
| Data row | Pay — GBP 48.00 to Example Supplies, ORDER-1042 | | |
| Data row | Pay from — Current account ending 1234 | | |
| Button | Proceed | | Return to provider |
| Button | Cancel | | Cancelled |

## Screen: Review overdraft warning

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your overdraft warning | 1 | |
| Warning notice | This payment would take your account into overdraft. | | |
| Data row | Pay — GBP 24.50 to Example Energy, BILL-1042 | | |
| Button | Proceed | | Return to provider |
| Button | Cancel | | Cancelled |

## Screen: Review changed date

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review the change to your requested date | 2 | | |
| Data row | Scheduled payment — 15 June 2027 changes to 16 June 2027 | | | Variant is Scheduled Payments |
| Data row | October standing order — 15 October 2027 changes to 18 October 2027; other dates are unchanged | | | Variant is Standing Orders |
| Button | Proceed | | Return to provider | |
| Button | Cancel | | Cancelled | |

## Screen: Review bank quote

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review the exchange rate and charges | 3 | | |
| Data row | Beneficiary receives — EUR 100.00 | | | |
| Data row | Indicative rate — GBP 1 = EUR 1.20; estimated total GBP 85.33 including GBP 2.00 fee | | | Bank quote is Indicative rate |
| Data row | Firm quote — GBP 1 = EUR 1.25; total GBP 82.00 including GBP 2.00 fee | | | Bank quote is Firm quote |
| Text | Sample validity: 60 seconds. This simulator does not run a timer. | | | Bank quote is Firm quote |
| Button | Proceed | | Return to provider | |
| Button | Cancel | | Cancelled | |

## Screen: Complete batch details

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Supply the shared scheme and date | | |
| Data row | Shared scheme — Faster Payments | | |
| Data row | Shared date — 15 June 2027 | | |
| Button | Use sample scheme and date | | Review bank instruction |
| Secondary button | Cancel | | Cancelled |

## Screen: Review bank instruction

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review your payment instruction | 4 | | |
| Data row | Bulk — Both payments use account ending 1234, Faster Payments, 15 June 2027 | | | Scenario is Complete bulk or Bulk missing debit account |
| Data row | Batch — GBP 100.00 from account ending 1234 on 15 June; GBP 200.00 from account ending 5678 on 16 June 2027 | | | Scenario is Complete batch |
| Data row | Batch — Accounts ending 1234 and 5678; both use Faster Payments and 15 June 2027 | | | Scenario is Batch missing shared scheme and date |
| Data row | Payment — GBP 480.00 to Example Supplies, INV-1042 | | | Variant is Multi-authorisation Payments |
| Notice | Two approvals are required. This approval alone is not enough to complete the order. | | | Variant is Multi-authorisation Payments |
| Button | Proceed | | Return to provider | |
| Button | Cancel | | Cancelled | |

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
| Button | Continue | | Payment result | |

## Screen: Request sample funds check

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Check funds for the staged payment | 5 | |
| Data row | Amount — GBP 48.00 | | |
| Text | A check does not reserve funds or guarantee payment execution. | | |
| Button | View sample result | | Funds check result |

## Screen: Funds check result

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review the funds-check result | 5 | | |
| Data row | Bank response — Yes | 19 | | Scenario is Yes then submit |
| Data row | Bank response — No | 19 | | Scenario is No then stop or No then submit or No then recheck permitted or No then recheck unavailable |
| Text | The bank supplied enough sample data for [TPP name] to determine that funds cover the order. | 20 | | Scenario is Bank provides data |
| Text | The bank permits another check and your authentication is still valid. | | | Scenario is No then recheck permitted |
| Text | Your authentication has expired. A repeat check is not available in this run. | | | Scenario is No then recheck unavailable |
| Button | Submit payment | | Payment result | Scenario is Yes then submit or No then submit or Bank provides data |
| Button | Stop without submitting | | Not submitted | Scenario is No then stop or No then recheck unavailable |
| Button | Request another sample check | | Repeat funds check | Scenario is No then recheck permitted |

## Screen: Repeat funds check

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review the second funds-check result | 5 | |
| Data row | Second bank response — Yes | 19 | |
| Button | Submit payment | | Payment result |

## Screen: Approval pending

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Waiting for another approval | 4 | |
| Data row | Approvals — 1 of 2 | | |
| Text | The payment is pending further authorisation. | | |
| Button | Simulate the second approval | | Payment result |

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
| Data row | Scheduled date — 15 June 2027 | | | Scenario is Requested date available |
| Data row | Scheduled date — 16 June 2027 | | | Scenario is Bank proposes a different date |
| Title | Standing order set up | 21 | | Variant is Standing Orders |
| Data row | Term — Three payments | | | Term is Fixed term |
| Data row | Term — Ongoing | | | Term is Ongoing |
| Data row | October execution date — 18 October 2027 | | | Scenario is Different execution date |
| Title | Payment group accepted | | | Variant is Bulk or Batch Payments |
| Data row | Group accepted — SUPPLIERS-1042, two payments | | | Variant is Bulk or Batch Payments |
| Title | Second approval received | | | Variant is Multi-authorisation Payments |
| Data row | Approvals — 2 of 2 | | | Variant is Multi-authorisation Payments |
| Title | Payment initiated | 12 | | Variant is Account Selection at PISP or Account Selection at ASPSP |
| Title | Payment initiated | | | Variant is International Payments or Confirmation of Funds for PISPs or Payment Refunds |
| Data row | Final sample rate and debit — GBP 1 = EUR 1.25; GBP 82.00 including GBP 2.00 fee | | | Variant is International Payments |
| Text | [TPP name] received sample routing details for a possible refund. No refund was issued. | 7 | | Refund permission is Allow |
| Text | [TPP name] did not receive refund routing details. No refund was issued. | 7 | | Variant is Payment Refunds and Refund permission is not Allow |
| Text | This status does not confirm execution or settlement. | | | |
| Text | If the requested service includes saving and you supplied the details, you can simulate saving them or continue without saving. | | | Variant is International Payments or Payer route is Saved account or Enter sample account or Scenario is Account selected at PISP or Complete order without supplementary information |
| Secondary button | Simulate saving details | | Saving simulated | Variant is International Payments or Payer route is Saved account or Enter sample account or Scenario is Account selected at PISP or Complete order without supplementary information |
| Link | Continue without saving | | Continued without saving | Variant is International Payments or Payer route is Saved account or Enter sample account or Scenario is Account selected at PISP or Complete order without supplementary information |
| Button | Start again | | Restart | |

## Screen: Saving simulated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Success |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Saving simulated | | |
| Text | No details were stored. | | |
| Button | Start again | | Restart |

## Screen: Continued without saving

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Success |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Continued without saving | | |
| Text | No details were stored. | | |
| Button | Start again | | Restart |

## Screen: Cancelled

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Cancelled |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Instruction cancelled | | |
| Text | You cancelled before the instruction was submitted. | | |
| Button | Start again | | Restart |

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
| Text | Your bank could not authenticate this payment. | | |
| Button | Start again | | Restart |

## Screen: Not submitted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show outcome |
| Source | Illustrative variation |
| Outcome | Not submitted |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not submitted | | |
| Text | No payment was submitted after the funds check. | | |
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
| Title | Payment rejected | | |
| Text | The payment was submitted. The bank then rejected the instruction separately from the funds-check response. | | |
| Button | Start again | | Restart |