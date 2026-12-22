---
title: 'Wireframes: Account Selection at PISP'
excerpt: >-
  Configure the single domestic payment screens, routes and guidance markers for
  Account Selection at PISP.
hidden: true
---
Use these tables to configure the simulated single domestic payment journey. The main path follows the published wireframe’s sequence and roundel numbering. The screen copy, amounts, accounts, and payment statuses are examples, not live data or additional requirements.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Account Selection at PISP |
| Service | PIS |
| Guidance page | single-domestic-payments-acc-selection-pisp |
| Start screen | Choose payer account |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Choose payer account | PISP |
| Review and give consent | PISP |
| Authenticate | ASPSP |
| Show payment status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Scenario | Payment initiated | Yes | Follow the complete-order path without a second confirmation at the bank. |
| Scenario | Authentication fails | | Follow an illustrative failure path with no payment initiation. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Authenticate payment | Authenticate | Scenario is Authentication fails | Payment not initiated |

## Screen: Choose payer account

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Choose payer account |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose an account to pay from | | |
| Data row | Payment amount — GBP 24.50 | 1 | |
| Data row | Payee — Example Energy | | |
| Data row | Reference — BILL-1042 | | |
| Account list | [ASPSP] current account — ending 1234 | 2 | |
| Button | Review payment | | Review and give consent |

## Screen: Review and give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Review and give consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your payment | 3 | |
| Data row | Amount — GBP 24.50 | | |
| Data row | Payee — Example Energy | | |
| Data row | Pay from — [ASPSP] current account ending 1234 | | |
| Data row | Reference — BILL-1042 | | |
| Text | We’ll send you to [ASPSP] to authenticate this payment. | 4 | |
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
| Text | You’ll authenticate the payment with your bank. | | |
| Button | Continue to simulate the redirect | | Authenticate payment |

## Screen: Authenticate payment

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate your payment | | |
| Text | Pay GBP 24.50 to Example Energy. | 6 | |
| Text | Authenticating will make this payment. | 7 | |
| Biometric | Simulated strong customer authentication. Don’t enter any real credentials. | 8 | |
| Button | Authenticate | | Return to PISP |

## Screen: Return to PISP

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 9 | |
| Text | Authentication is complete. There’s nothing else to confirm at [ASPSP]. | | |
| Button | Continue to simulate the automatic return | | Payment initiated |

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
| Title | Payment initiated | 10 | |
| Data row | Amount — GBP 24.50 | | |
| Data row | Payee — Example Energy | | |
| Data row | Payment ID — DEMO-PAY-1042 | | |
| Data row | Latest status — Execution not yet confirmed | 12 | |
| Small print | This simulation does not request later status updates. | | |
| Choice list | Don’t save my payer account details; Save my payer account details for future payments | 11 | |
| Small print | This choice is illustrative. No account details are stored. | | |
| Button | Start again | | Restart |

## Screen: Payment not initiated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Failed |
| Outcome summary | The bank could not authenticate the customer. No payment was initiated. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not initiated | | |
| Text | We couldn’t authenticate this payment with [ASPSP]. | | |
| Button | Start again | | Restart |