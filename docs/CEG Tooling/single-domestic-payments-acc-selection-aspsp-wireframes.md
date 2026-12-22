---
title: 'Wireframes: Account Selection at ASPSP'
excerpt: >-
  Configure the screens, routes, and guidance markers for bank-side account
  selection.
hidden: true
---
Use these tables to configure the Account Selection at ASPSP simulation. The main path follows the published sequence and roundel numbering. Names, account details, payment status, and screen copy are simulated.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Account Selection at ASPSP |
| Service | PIS |
| Guidance page | single-domestic-payments-acc-selection-aspsp |
| Start screen | Choose account provider |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Choose account provider | PISP |
| Give payment consent | PISP |
| Authenticate | ASPSP |
| Select account and submit | ASPSP |
| Show payment status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Scenario | Payment initiated | Yes | Follow the published path through bank-side account selection. |
| Scenario | Authentication fails | | Follow an illustrative failure path without payment initiation. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Authenticate | Authenticate | Scenario is Authentication fails | Payment not initiated |

## Screen: Choose account provider

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Choose account provider |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose your bank | | |
| Data row | Amount — GBP 24.50 | 1 | |
| Data row | Payee — Example Energy | | |
| Data row | Reference — BILL-1042 | | |
| Bank list | Global Bank; Safe Bank | 2 | |
| Button | Review payment | | Give payment consent |

## Screen: Give payment consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Give payment consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your payment | 3 | |
| Data row | Amount — GBP 24.50 | | |
| Data row | Payee — Example Energy | | |
| Data row | Account provider — [ASPSP] | | |
| Data row | Reference — BILL-1042 | | |
| Text | We’ll send you to [ASPSP] to authenticate and select the account to pay from. | 4 | |
| Button | Agree and go to [ASPSP] | | Redirect to bank |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate |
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
| Stage | Authenticate |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate with [ASPSP] | | |
| Data row | Payment — GBP 24.50 to Example Energy | | |
| Biometric | Simulated strong customer authentication. Don’t enter real credentials. | 6 | |
| Text | Authenticate to continue. You’ll choose the account and submit the payment next. | 7 | |
| Button | Authenticate | | Select account and submit |

## Screen: Select account and submit

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Select account and submit |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Confirm payment account | 8 | |
| Data row | Amount — GBP 24.50 | | |
| Data row | Payee — Example Energy | | |
| Data row | Payee account — Demo account ending 9876 | | |
| Data row | Reference — BILL-1042 | | |
| Account list | Current account — ending 1234 | 9 | |
| Text | Select the account to pay from. Selecting Proceed will make the payment. | 10 | |
| Button | Proceed | | Return to PISP |
| Secondary button | Cancel | | Payment cancelled |

## Screen: Return to PISP

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 11 | |
| Button | Continue to simulate the return | | Payment initiated |

## Screen: Payment initiated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Back allowed | No |
| Outcome | Success |
| Outcome summary | The payment was initiated in this simulation. This does not confirm settlement. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment initiated | 12 | |
| Data row | Payment ID — DEMO-PAY-1042 | | |
| Data row | Latest status — Execution not yet confirmed | 13 | |
| Small print | This simulation does not fetch later status updates. | | |
| Button | Start again | | Restart |

## Screen: Payment cancelled

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Cancelled |
| Outcome summary | The customer cancelled before submission. No payment was initiated. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment cancelled | | |
| Button | Start again | | Restart |

## Screen: Payment not initiated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Failed |
| Outcome summary | Authentication failed. No payment was initiated. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not initiated | | |
| Button | Start again | | Restart |