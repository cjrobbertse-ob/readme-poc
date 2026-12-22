---
title: 'Wireframes: Confirmation of Funds for PISPs'
excerpt: >-
  Configure funds-check branches and separate initiation outcomes for a sample
  payment.
hidden: true
---
Configure a simulated funds check for a single immediate domestic payment. The progress screens expose exchanges between providers for demonstration. The simulator does not query a real balance, send a payment or validate live authorisation.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Confirmation of Funds for PISPs |
| Service | PIS |
| Guidance page | confirmation-of-funds-pisp |
| Start screen | Review payment |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Stage payment | PISP |
| Authenticate | ASPSP |
| Check funds | PISP |
| Show initiation status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Scenario | Yes then submit | Yes | The bank confirms sufficient funds and accepts the instruction for processing. |
| Scenario | No then stop | | The bank reports insufficient funds and the PISP does not submit. |
| Scenario | No then submit | | The bank reports insufficient funds; the PISP submits and the bank rejects initiation in this example. |
| Scenario | Bank provides data | | The bank cannot answer directly, so the PISP determines that funds are sufficient from the data provided. |
| Scenario | No then recheck permitted | | The bank allows a repeat check and the authorisation is still valid. The second sample result is Yes. |
| Scenario | No then recheck unavailable | | The bank allows repeat checks, but the sample authorisation has expired. The PISP stops without a second request. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Request confirmation | Check sample funds | Scenario is No then stop | Funds insufficient |
| Request confirmation | Check sample funds | Scenario is No then submit | Funds insufficient |
| Request confirmation | Check sample funds | Scenario is Bank provides data | Bank provides funds data |
| Request confirmation | Check sample funds | Scenario is No then recheck permitted | Repeat check allowed |
| Request confirmation | Check sample funds | Scenario is No then recheck unavailable | Repeat check unavailable |
| Funds insufficient | Continue | Scenario is No then submit | Initiation rejected |

## Screen: Review payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Stage payment |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review and consent to your payment | 1 | |
| Data row | Amount — GBP 48.00 | | |
| Data row | Payee — Example Energy | | |
| Data row | Payee account — 00-00-00 / 00000000 (demo only) | | |
| Data row | Reference — BILL-1042 | | |
| Account list | [ASPSP] current account — ending 1234 | | |
| Text | When you give consent, we’ll stage the payment with [ASPSP] and send you there to authenticate. | | |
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
| Title | Taking you to [ASPSP] | 2 | |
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
| Text | Pay GBP 48.00 to Example Energy. | | |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 3 | |
| Button | Authenticate | | Return to PISP |

## Screen: Return to PISP

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Check funds |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 4 | |
| Button | Continue to simulate the return | | Request confirmation |

## Screen: Request confirmation

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Request confirmation of funds | 5 | |
| Text | The bank has authenticated the customer. The PISP can now check funds for the staged GBP 48.00 payment. | | |
| Button | Check sample funds | | Funds available |

## Screen: Funds available

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Funds available at the time of the check | 6 | |
| Data row | Direct response from bank — Yes | | |
| Text | The PISP can submit the instruction. The check does not guarantee execution. | 8 | |
| Button | Simulate PISP submission | | Initiation accepted |

## Screen: Bank provides funds data

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | PISP determines availability from bank data | 7 | |
| Text | The bank cannot adequately answer Yes or No directly. It provides the information the PISP needs to determine funds availability. | | |
| Data row | PISP determination — Sufficient funds at the time of the check | | |
| Text | The PISP can submit the instruction. | 8 | |
| Button | Simulate PISP submission | | Initiation accepted |

## Screen: Funds insufficient

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Insufficient funds at the time of the check | 9 | | |
| Data row | Direct response from bank — No | 6 | | |
| Text | In this scenario, the PISP stops without submitting the payment. | | | Scenario is No then stop |
| Text | In this scenario, the PISP submits despite the No. The bank’s initiation response is separate. | | | Scenario is No then submit |
| Button | Continue to sample initiation outcome | | Payment not submitted | |

## Screen: Repeat check allowed

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Insufficient funds; another check is possible | 9 | |
| Data row | First bank response — No | 6 | |
| Text | The bank permits repeat checks and the authorisation is still valid in this example. | | |
| Button | Simulate repeat check | | Funds available |

## Screen: Repeat check unavailable

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Check funds |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Insufficient funds; no repeat check | 9 | |
| Data row | Bank response — No | 6 | |
| Text | The authorisation has expired. Although the bank permits repeat checks, the PISP cannot repeat this check. | | |
| Button | Continue to sample initiation outcome | | Payment not submitted |

## Screen: Initiation accepted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show initiation status |
| Outcome | Success |
| Outcome summary | The sample bank accepted initiation for processing. Execution and settlement are not confirmed. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment initiation accepted | | |
| Data row | Latest funds check — Sufficient at the time of the check | | |
| Data row | Initiation status — Accepted for processing | | |
| Data row | Execution status — Not confirmed | | |
| Button | Start again | | Restart |

## Screen: Initiation rejected

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show initiation status |
| Outcome | Failed |
| Outcome summary | The PISP submitted the sample instruction after a No, but the bank rejected initiation. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment initiation rejected | | |
| Data row | Funds check — Insufficient funds | | |
| Data row | Initiation status — Submitted to the bank; rejected | | |
| Button | Start again | | Restart |

## Screen: Payment not submitted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show initiation status |
| Outcome | Cancelled |
| Outcome summary | The PISP stopped after the sample funds check and did not submit the instruction. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not submitted | | |
| Data row | Funds check — Insufficient funds | | |
| Data row | Initiation status — Not submitted | | |
| Button | Start again | | Restart |