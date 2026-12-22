---
title: 'Wireframes: Scheduled Payments – Future Dated'
excerpt: >-
  Configure screens, routes and guidance markers for a simulated future-dated
  payment.
hidden: true
---
Use these tables to configure a simulated one-off scheduled payment. The roundels follow the written CEG guidance. The screen text, accounts and dates are simulated; the journey does not submit a real payment.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Scheduled Payments – Future Dated |
| Service | PIS |
| Guidance page | single-domestic-scheduled-payments |
| Start screen | Set up payment |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |
| Requested date | 15 June 2027 |
| Adjusted date | 16 June 2027 |

## Stages

| Stage | Party |
| --- | --- |
| Set up payment | PISP |
| Give consent | PISP |
| Authenticate and review | ASPSP |
| Show scheduling status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Scenario | Requested date available | Yes | The bank keeps the requested date and returns without an extra confirmation screen. |
| Scenario | Bank proposes a different date | | The bank explains the changed date and lets the customer proceed or cancel before scheduling. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Authenticate | Authenticate | Scenario is Bank proposes a different date | Review different execution date |

## Screen: Set up payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up payment |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Schedule a one-off payment | | |
| Data row | Amount — GBP 24.50 | 1 | |
| Data row | Payee — Example Energy | | |
| Data row | Reference — BILL-1042 | | |
| Account list | [ASPSP] current account — ending 1234 | 2 | |
| Data row | Expected execution date — [Requested date] | 3 | |
| Small print | The provider prefilled this sample date. This is a single payment, not a standing order. | | |
| Button | Review payment | | Give consent |

## Screen: Give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Give consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your scheduled payment | 4 | |
| Data row | Amount — GBP 24.50 | | |
| Data row | Payee — Example Energy | | |
| Data row | Pay from — [ASPSP] current account ending 1234 | | |
| Data row | Reference — BILL-1042 | | |
| Data row | Expected execution date — [Requested date] | | |
| Text | We’ll send you to [ASPSP] to complete the setup. | 5 | |
| Button | Agree and go to [ASPSP] | | Redirect to bank |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate and review |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | 6 | |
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
| Text | Schedule GBP 24.50 to Example Energy. | | |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 7 | |
| Button | Authenticate | | Return to PISP |

## Screen: Review different execution date

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review a change to your execution date | 8 | |
| Data row | Amount — GBP 24.50 | | |
| Data row | Payee — Example Energy | | |
| Data row | Requested date — [Requested date] | | |
| Data row | Date the bank will use — [Adjusted date] | | |
| Notice | In this example, the bank cannot execute the payment on the requested date and offers the next available date instead. | | |
| Text | Select Proceed to commit the payment for [Adjusted date]. Select Cancel to return without scheduling it. | 9 | |
| Button | Proceed | | Return to PISP |
| Button | Cancel | | Scheduling cancelled |

## Screen: Return to PISP

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show scheduling status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 10 | |
| Button | Continue to simulate the automatic return | | Payment scheduled |

## Screen: Payment scheduled

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show scheduling status |
| Back allowed | No |
| Outcome | Success |
| Outcome summary | The bank accepted the schedule in this simulation. The payment has not executed or settled. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment scheduled | 11 | | |
| Data row | Payment ID — DEMO-PAY-1042 | | | |
| Data row | Expected execution date — [Requested date] | | | Scenario is Requested date available |
| Data row | Expected execution date — [Adjusted date] | | | Scenario is Bank proposes a different date |
| Data row | Latest status — Scheduled, not executed | 13 | | |
| Text | To change or cancel this scheduled payment, use [ASPSP]’s own online banking channel if it supports the action. | 12 | | |
| Button | Start again | | Restart | |

## Screen: Scheduling cancelled

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show scheduling status |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | The customer cancelled before scheduling. No payment was scheduled. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not scheduled | | |
| Button | Start again | | Restart |