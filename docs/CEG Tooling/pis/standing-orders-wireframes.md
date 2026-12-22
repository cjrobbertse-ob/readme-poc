---
title: 'Wireframes: Standing Orders'
excerpt: >-
  Configure screens, routes and guidance markers for the standing-order
  simulation.
hidden: true
---
Configure a simulated standing order with a fixed term or no end date, and compare what the bank displays when an execution date changes. All account and schedule details are examples; the simulator does not submit a standing order.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Standing Orders |
| Service | PIS |
| Guidance page | standing-orders |
| Start screen | Set up standing order |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Set up standing order | PISP |
| Give consent | PISP |
| Authenticate and review | ASPSP |
| Show setup status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Term | Fixed term | Yes | The example ends after three monthly payments. |
| Term | Ongoing | | The example repeats monthly with no end date. |
| Scenario | Dates unchanged | Yes | The bank shows the requested schedule with no date difference. |
| Scenario | Different execution date | | The bank shows a different execution date for the October payment only. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Authenticate | Authenticate | Scenario is Different execution date | Review different execution date |

## Screen: Set up standing order

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up standing order |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Set up a standing order | | | |
| Data row | Payee — Example Arts Club | 1 | | |
| Data row | Payee account — 00-00-00 / 00000000 | | | |
| Data row | Payment reference — CLUB-1042 | | | |
| Data row | First payment — GBP 25.00 on 15 September 2027 | 2 | | |
| Data row | Recurring payment — GBP 30.00 monthly on the 15th | | | |
| Data row | Term — 3 payments | | | Term is Fixed term |
| Data row | Term — No end date | | | Term is Ongoing |
| Account list | [ASPSP] current account — ending 1234 | 3 | | |
| Button | Review standing order | | Give consent | |

## Screen: Give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Give consent |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review your standing order | 4 | | |
| Data row | Payee — Example Arts Club | | | |
| Data row | Payee account — 00-00-00 / 00000000 | | | |
| Data row | Payment reference — CLUB-1042 | | | |
| Data row | Pay from — [ASPSP] current account ending 1234 | | | |
| Data row | First payment — GBP 25.00 on 15 September 2027 | | | |
| Data row | Recurring payment — GBP 30.00 monthly on the 15th | | | |
| Data row | Term — 3 payments | | | Term is Fixed term |
| Data row | Term — No end date | | | Term is Ongoing |
| Text | We’ll send you to [ASPSP] to complete setup. | 5 | | |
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
| Title | Taking you to [ASPSP] | 6 | |
| Button | Continue to simulate the redirect | | Authenticate |

## Screen: Authenticate

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Authenticate with [ASPSP] | | | |
| Data row | Payee — Example Arts Club | 8 | | Scenario is Dates unchanged |
| Data row | Payment reference — CLUB-1042 | | | |
| Data row | Pay from — [ASPSP] current account ending 1234 | | | |
| Data row | First payment — GBP 25.00 on 15 September 2027 | | | |
| Data row | Recurring payment — GBP 30.00 monthly on the 15th | | | |
| Data row | Term — 3 payments | | | Term is Fixed term |
| Data row | Term — No end date | | | Term is Ongoing |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 7 | | |
| Button | Authenticate | | Return to PISP | |

## Screen: Review different execution date

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review the October execution date | 8 | | |
| Data row | Payee — Example Arts Club | | | |
| Data row | Payment reference — CLUB-1042 | | | |
| Data row | Pay from — [ASPSP] current account ending 1234 | | | |
| Data row | First payment — GBP 25.00 on 15 September 2027 | | | |
| Data row | Recurring payment — GBP 30.00 monthly on the 15th | | | |
| Data row | Term — 3 payments | | | Term is Fixed term |
| Data row | Term — No end date | | | Term is Ongoing |
| Data row | Scheduled October date — 15 October 2027 | | | |
| Data row | Date the bank will use — 18 October 2027 | | | |
| Notice | The bank will use a different date for the October payment only. The recurring schedule does not change. | | | |
| Text | Select Proceed to commit to setting up this standing order, or Cancel to return without setting it up. | 9 | | |
| Button | Proceed | | Return to PISP | |
| Button | Cancel | | Return after cancellation | |

## Screen: Return to PISP

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show setup status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 10 | |
| Button | Continue to simulate the return | | Standing order set up |

## Screen: Standing order set up

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show setup status |
| Back allowed | No |
| Outcome | Success |
| Outcome summary | The bank accepted the standing order in this simulation. No individual payment has executed or settled. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Standing order set up | 11 | | |
| Data row | First expected payment — GBP 25.00 on 15 September 2027 | | | |
| Data row | Recurring payment — GBP 30.00 monthly on the 15th | | | |
| Data row | Term — 3 payments | | | Term is Fixed term |
| Data row | Term — No end date | | | Term is Ongoing |
| Data row | October payment expected on — 18 October 2027 | | | Scenario is Different execution date |
| Text | To amend or cancel this standing order, use [ASPSP]’s own online banking channel where supported. | 12 | | |
| Data row | Latest status — Standing order set up; first payment not yet executed | 13 | | |
| Button | Start again | | Restart | |

## Screen: Return after cancellation

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show setup status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 10 | |
| Button | Continue to simulate the return | | Setup cancelled |

## Screen: Setup cancelled

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show setup status |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Cancelled |
| Outcome summary | The customer cancelled before setup. No standing order was created. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Standing order not set up | | |
| Button | Start again | | Restart |