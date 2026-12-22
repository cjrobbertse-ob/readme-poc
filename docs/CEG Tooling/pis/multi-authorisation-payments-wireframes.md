---
title: 'Wireframes: Multi-authorisation Payments'
excerpt: >-
  Configure the account selection, bank review and approval status paths for a
  sample multi-authorisation payment.
hidden: true
---
Configure a simulated payment that needs two approvals. The accounts, dates and signatories are examples. The simulator does not submit a payment or collect actual approvals.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Multi-authorisation Payments |
| Service | PIS |
| Guidance page | multi-authorisation-payments |
| Start screen | Set up payment |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Set up payment | PISP |
| Give consent | PISP |
| Authenticate and review | ASPSP |
| Show payment status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Scenario | Account selected at PISP | Yes | The customer supplies the debit account at the payment provider. The bank displays supplementary information. |
| Scenario | Account selected at bank | | The customer supplies the missing debit account at the bank after authenticating. |
| Scenario | Complete order without supplementary information | | The customer supplies the account at the PISP and the bank returns without a separate review screen. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Authenticate | Authenticate | Scenario is Account selected at bank | Choose debit account |
| Authenticate | Authenticate | Scenario is Complete order without supplementary information | Return after submission |

## Screen: Set up payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up payment |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Set up a supplier payment | | | |
| Data row | Amount — GBP 480.00 | 1 | | |
| Data row | Payee — Example Supplies | | | |
| Data row | Payee account — 00-00-00 / 00000000 (demo only) | | | |
| Data row | Reference — INV-1042 | | | |
| Account list | [ASPSP] business account — ending 1234 | 2 | | Scenario is Account selected at PISP |
| Data row | Debit account — choose at [ASPSP] | 2 | | Scenario is Account selected at bank |
| Account list | [ASPSP] business account — ending 1234 | 2 | | Scenario is Complete order without supplementary information |
| Button | Review payment | | Give consent | |

## Screen: Give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Give consent |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review your payment and give consent | 3 | | |
| Data row | Amount — GBP 480.00 | | | |
| Data row | Payee — Example Supplies | | | |
| Data row | Payee account — 00-00-00 / 00000000 (demo only) | | | |
| Data row | Reference — INV-1042 | | | |
| Data row | Debit account — [ASPSP] business account ending 1234 | | | Scenario is Account selected at PISP |
| Data row | Debit account — choose at [ASPSP] | | | Scenario is Account selected at bank |
| Data row | Debit account — [ASPSP] business account ending 1234 | | | Scenario is Complete order without supplementary information |
| Text | We’ll send you to [ASPSP] to complete this step. | 4 | | |
| Button | Agree and go to [ASPSP] | | Redirect to bank | |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate and review |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | 5 | |
| Button | Continue to simulate the redirect | | Authenticate |

## Screen: Authenticate

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate with [ASPSP] | | |
| Text | Pay GBP 480.00 to Example Supplies. | | |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 6 | |
| Button | Authenticate | | Review at bank |

## Screen: Choose debit account

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose the debit account | 2 | |
| Account list | [ASPSP] business account — ending 1234 | | |
| Button | Confirm debit account | | Review at bank |

## Screen: Review at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review the payment before you proceed | 11 | |
| Notice | This payment needs two approvals before it can execute. | 7 | |
| Data row | Payment — GBP 480.00 to Example Supplies | 8 | |
| Data row | Debit account — business account ending 1234 | | |
| Data row | Payee account — 00-00-00 / 00000000 (demo only) | | |
| Data row | Reference — INV-1042 | | |
| Data row | Required signatories — Alex Morgan and Sam Patel (sample signatories) | 9 | |
| Text | Select Proceed to submit the instruction for further approval. Select Cancel to leave without submitting it. | 10 | |
| Button | Proceed | | Return after submission |
| Button | Cancel | | Return after cancellation |

## Screen: Return after submission

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 12 | |
| Button | Continue to simulate the return | | Awaiting approvals |

## Screen: Awaiting approvals

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment submitted, awaiting approvals | 13 | | |
| Data row | Payment ID — DEMO-MA-1042 | | | |
| Data row | Approvals received — 1 of 2 | | | |
| Data row | Status last updated — 15 June 2027, 10:00 BST | | | |
| Data row | Approval deadline — 16 June 2027, 17:00 BST | | | |
| Data row | Execution status — Not executed | | | |
| Button | View sample status update | 15 | Approval status updated | |
| Link | Review whether to save the account details you supplied | 14 | Save account details | Scenario is Account selected at PISP |
| Link | Review whether to save the account details you supplied | 14 | Save account details | Scenario is Complete order without supplementary information |

## Screen: Save account details

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Save account details for future payments? | 14 | |
| Text | Choose whether to save the account details for future payments in this service. Your choice does not affect payment approval. | | |
| Button | Continue without saving | | Awaiting approvals |
| Button | Agree to save sample details | | Sample details saved |

## Screen: Sample details saved

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Account details saved in this simulation | | |
| Button | Return to payment status | | Awaiting approvals |

## Screen: Approval status updated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Success |
| Outcome summary | The bank reports all approvals received. It has not confirmed execution or settlement. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | All required approvals received | 15 | |
| Data row | Payment ID — DEMO-MA-1042 | | |
| Data row | Approvals received — 2 of 2 | | |
| Data row | Status last updated — 15 June 2027, 14:30 BST | | |
| Data row | Execution status — Not yet confirmed by the bank | | |
| Button | Start again | | Restart |

## Screen: Return after cancellation

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 12 | |
| Button | Continue to simulate the return | | Payment not submitted |

## Screen: Payment not submitted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | The customer cancelled before submitting the payment for further approval. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not submitted | | |
| Button | Start again | | Restart |