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
| Choose account at bank | ASPSP |
| Authenticate | ASPSP |
| Show payment status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Scenario | Payment initiated | Yes | Follow the complete-order path without a second confirmation at the bank. |
| Scenario | Authentication fails | | Follow an illustrative failure path with no payment initiation. |
| Scenario | Supplementary information required | | Review a simulated overdraft warning the bank would also show in its direct online journey. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Authenticate payment | Authenticate | Scenario is Authentication fails | Payment not initiated |
| Authenticate payment | Authenticate | Scenario is Supplementary information required | Review overdraft warning |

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
| Text | Choose how to identify the account you’ll pay from. | 2 | |
| Button | Use saved account ending 1234 | | Review and give consent |
| Secondary button | Enter payer account details | | Use sample account details |
| Link | Choose the account at my bank | | Review payment before bank selection |

## Screen: Use sample account details

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Choose payer account |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Enter payer account details | | |
| Text | This demo uses a sample account instead of asking for real bank details. | | |
| Data row | Sample payer account — [ASPSP] current account ending 5678 | | |
| Button | Use sample account ending 5678 | | Review payment with sample account |
| Secondary button | Choose a different method | | Back |

## Screen: Review payment with sample account

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Review and give consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your payment | | |
| Data row | Amount — GBP 24.50 | | |
| Data row | Payee — Example Energy | | |
| Data row | Pay from — [ASPSP] current account ending 5678 | | |
| Data row | Reference — BILL-1042 | | |
| Text | We’ll send you to [ASPSP] to authenticate this payment. | | |
| Button | Agree and go to [ASPSP] | | Redirect to bank |

## Screen: Review payment before bank selection

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Review and give consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your payment | | |
| Data row | Amount — GBP 24.50 | | |
| Data row | Payee — Example Energy | | |
| Data row | Reference — BILL-1042 | | |
| Text | You’ll choose the account to pay from at [ASPSP]. This variation does not send a complete order with the payer account already selected. | | |
| Button | Agree and go to [ASPSP] | | Redirect for bank account selection |

## Screen: Redirect for bank account selection

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Choose account at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | | |
| Text | Choose the account to pay from and authenticate with your bank. | | |
| Button | Continue to simulate the redirect | | Select account at bank |

## Screen: Select account at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Choose account at bank |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose the account to pay from | | |
| Account list | Current account — ending 9012 | | |
| Button | Continue to authentication | | Authenticate payment |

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
| Text | Authenticating will make this payment. | 7 | | Scenario is not Supplementary information required |
| Text | After authenticating, you’ll review an overdraft warning before deciding whether to proceed. | | | Scenario is Supplementary information required |
| Biometric | Simulated strong customer authentication. Don’t enter any real credentials. | 8 | |
| Button | Authenticate | | Return to PISP |

## Screen: Review overdraft warning

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your overdraft warning | 107 | |
| Warning notice | This payment would take your account into overdraft. | | |
| Data row | Amount — GBP 24.50 | | |
| Data row | Payee — Example Energy | | |
| Data row | Payment reference — BILL-1042 | 108 | |
| Text | Select Proceed to make this payment, or Cancel to return to [TPP name] without making it. | 109 | |
| Button | Proceed | | Return to PISP |
| Button | Cancel | | Payment cancelled |

## Screen: Payment cancelled

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Cancelled |
| Outcome summary | The customer cancelled after reviewing the overdraft warning. No payment was initiated. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment cancelled | | |
| Text | You cancelled at [ASPSP]. No payment was initiated. | | |
| Button | Start again | | Restart |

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
| Text | Where the service you requested includes saving payer details and you supplied those details, you can choose whether the PISP saves them. The controls below demonstrate that optional choice; they do not store data. | 11 | |
| Button | Simulate saving payer account details | | Saving simulated |
| Secondary button | Continue without saving | | Continued without saving |

## Screen: Saving simulated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The payment was initiated. Saving payer details was simulated; nothing was stored. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Saving simulated | | |
| Button | Start again | | Restart |

## Screen: Continued without saving

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The payment was initiated. No payer account details were stored. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Continued without saving | | |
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