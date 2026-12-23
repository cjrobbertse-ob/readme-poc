---
title: 'Wireframes: Combined VRP'
excerpt: Configure the combined VRP screens, account routes and payment scenarios.
hidden: true
---
Use these screen definitions to simulate all three VRP variants without changing the individual wireframe pages. All screens are illustrative and use sample values. The [review page](/docs/review-vrp-payments) shows the available combinations.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Combined Variable Recurring Payments |
| Service | VRP |
| Guidance page | vrp-payments |
| Start screen | Configure consent |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Set up consent | PISP |
| Authenticate consent | ASPSP |
| Attempt payment | PISP |
| Show result | PISP |

## Options

| Option | Choice | Default | Available when | Description |
| --- | --- | --- | --- | --- |
| Variant | SCA exemption | Yes | | Later payments can use an exemption if the bank applies one. |
| Variant | Sweeping access | | | Transfer to savings within the sweeping consent. |
| Variant | Delegated SCA | | | Authenticate each later payment separately. |
| Account selection | At PISP | Yes | Variant is not Delegated SCA | Select the debit account at the payment provider. |
| Account selection | At bank | | | Select the debit account with the bank. |
| Scenario | Eligible payment | Yes | Variant is SCA exemption | The bank applies an available exemption. |
| Scenario | Above per-payment limit | | Variant is SCA exemption or Delegated SCA | GBP 40.00 exceeds the GBP 30.00 cap. |
| Scenario | Above cumulative limit | | Variant is SCA exemption | The new monthly total would be GBP 110.00. |
| Scenario | Consent revoked | | | Consent is revoked before the attempt. |
| Scenario | Bank requires SCA | | Variant is not Delegated SCA | The unattended attempt does not initiate. |
| Scenario | Within prorated limit | | Variant is Sweeping access | GBP 13.00 total is within the GBP 17.00 October cap. |
| Scenario | Above prorated limit | | Variant is Sweeping access | GBP 19.00 total exceeds the GBP 17.00 October cap. |
| Scenario | Within limits | | Variant is Delegated SCA | The bank accepts initiation after delegated authentication. |
| Scenario | Authentication incomplete | | Variant is Delegated SCA | No instruction is submitted. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Redirect to bank | Continue | Account selection is At bank | Choose account |
| Consent confirmed | Simulate a later payment | Variant is Delegated SCA | Choose payee |
| Later payment | Simulate attempt | Scenario is Above per-payment limit or Above cumulative limit or Above prorated limit or Consent revoked | Payment rejected |
| Later payment | Simulate attempt | Scenario is Bank requires SCA | Additional authentication required |
| Authenticate payment | Authenticate this payment | Scenario is Authentication incomplete | Payment not submitted |
| Authenticate payment | Authenticate this payment | Scenario is Above per-payment limit or Consent revoked | Payment rejected |

## Screen: Configure consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Set your recurring payment rules | 1 | | |
| Data row | Fixed payee — Example Energy | | | Variant is SCA exemption |
| Data row | Destination — Savings account ending 5678 | | | Variant is Sweeping access |
| Text | Choose the payee when you make a later payment. | | | Variant is Delegated SCA |
| Data row | Per-payment limit — GBP 30.00 | | | Variant is not Sweeping access |
| Data row | Calendar month / year — GBP 100.00 / GBP 900.00 | | | Variant is not Sweeping access |
| Data row | Per-payment limit — GBP 15.00 | | | Variant is Sweeping access |
| Text | Sweeping starts 15 October 2027 and lasts until revoked. The first month has 17 eligible days out of 31, giving a GBP 17.00 cap. Later full months allow GBP 31.00, with GBP 100.00 per consent-aligned year. | | | Variant is Sweeping access |
| Data row | Duration — Ongoing until revoked | | | Variant is SCA exemption |
| Data row | Expires — 31 December 2027 | | | Variant is Delegated SCA |
| Account list | [ASPSP] current account — ending 1234 | 15 | | Account selection is At PISP |
| Text | Select your debit account at [ASPSP]. | 2 | | Account selection is At bank |
| Button | Review consent | | Review consent | |

## Screen: Review consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review what you are agreeing to | 3 | | |
| Text | Allow [TPP name] to pay Example Energy up to GBP 30.00 per payment, GBP 100.00 per calendar month and GBP 900.00 per calendar year until revoked. | 11 | | Variant is SCA exemption |
| Text | Allow [TPP name] to transfer to savings ending 5678 from 15 October 2027 until revoked: GBP 15.00 per payment, GBP 17.00 in the first October, GBP 31.00 in later full months and GBP 100.00 per consent-aligned year. | 11 | | Variant is Sweeping access |
| Text | Allow [TPP name] to initiate payments up to GBP 30.00 each, GBP 100.00 per calendar month and GBP 900.00 per calendar year until 31 December 2027. Authenticate each payment separately. | 11 | | Variant is Delegated SCA |
| Data row | Debit account — Ending 1234 | | | Account selection is At PISP |
| Data row | Debit account — Choose at [ASPSP] | | | Account selection is At bank |
| Link | View sample terms | 12 | Sample terms | |
| Text | You’ll go to [ASPSP] to authenticate your consent. | 13 | | |
| Button | Agree and go to bank | | Redirect to bank | |

## Screen: Sample terms

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Sample terms | | | |
| Text | [TPP name] can initiate payments only within your consent. You can revoke consent at the bank. | | | |
| Text | Each payment needs separate authentication. | | | Variant is Delegated SCA |
| Button | Return to consent | | Review consent | |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate consent |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | 14 | |
| Button | Continue | | Review at bank |

## Screen: Choose account

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose your debit account | | |
| Account list | [ASPSP] current account — ending 1234 | 2 | |
| Button | Confirm account | | Review at bank |

## Screen: Review at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review consent with [ASPSP] | 4 | | |
| Data row | Debit account — Ending 1234 | | | |
| Text | Example Energy; GBP 30.00 per payment, GBP 100.00 per calendar month and GBP 900.00 per calendar year; ongoing until revoked. | | | Variant is SCA exemption |
| Text | Savings ending 5678; GBP 15.00 per payment, GBP 17.00 in the first October, GBP 31.00 in later full months and GBP 100.00 per consent-aligned year; from 15 October 2027 until revoked. | 22 | | Variant is Sweeping access |
| Text | In this example, the bank adds your savings account to Trusted Beneficiaries for eligible sweeps. | 17 | | Variant is Sweeping access |
| Text | GBP 30.00 per payment, GBP 100.00 per calendar month and GBP 900.00 per calendar year; until 31 December 2027. Each payment requires separate authentication. | | | Variant is Delegated SCA |
| Button | Continue to authentication | 16 | Authenticate consent | |

## Screen: Authenticate consent

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate consent | | |
| Biometric | Simulate strong customer authentication for consent setup. Do not enter real credentials. | 5 | |
| Button | Authenticate consent | | Return to provider |

## Screen: Return to provider

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Attempt payment |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 18 | |
| Button | Continue | | Consent confirmed |

## Screen: Consent confirmed

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Attempt payment |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Consent set up | 6 | | |
| Data row | Consent ID — DEMO-VRP-1042 | | | Variant is not Sweeping access |
| Data row | Consent ID — DEMO-SWEEP-1042 | | | Variant is Sweeping access |
| Text | The bank confirmed consent. No payment has been initiated. | | | |
| Button | Simulate a later payment | | Later payment | |

## Screen: Later payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Attempt payment |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review the later payment attempt | | | |
| Data row | Payee — Example Energy | | | Variant is SCA exemption |
| Data row | Destination — Savings ending 5678 | | | Variant is Sweeping access |
| Data row | Amount — GBP 25.00 | | | Variant is SCA exemption and Scenario is not Above per-payment limit |
| Data row | Amount — GBP 40.00 | | | Scenario is Above per-payment limit |
| Data row | Already paid this month — GBP 85.00 | | | Scenario is Above cumulative limit |
| Data row | Amount — GBP 8.00 | | | Variant is Sweeping access and Scenario is not Above prorated limit |
| Data row | Amount — GBP 14.00 | | | Scenario is Above prorated limit |
| Data row | Already swept in October — GBP 5.00 of GBP 17.00 | | | Variant is Sweeping access |
| Text | The provider can request Confirmation of Funds before initiating. This simulator makes no funds check. | 19 | | |
| Button | Simulate attempt | | Payment initiated | |

## Screen: Choose payee

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Attempt payment |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Specify the payee for this payment | 20 | |
| Data row | Sample payee — Example Supplies | | |
| Data row | Sample account — 00-00-00 / 00000000 | | |
| Button | Use the sample payee | | Authenticate payment |

## Screen: Authenticate payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Attempt payment |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Verify and authenticate this payment | 21, 9 | | |
| Data row | Payee — Example Supplies | | | |
| Data row | Payee account — 00-00-00 / 00000000 | | | |
| Data row | Debit account — Ending 1234 | | | |
| Data row | Amount — GBP 40.00 | | | Scenario is Above per-payment limit |
| Data row | Amount — GBP 24.00 | | | Scenario is not Above per-payment limit |
| Data row | Reference — INV-1042 | | | |
| Text | Approval is tied to the displayed amount and payee. The provider can request Confirmation of Funds before submission; this simulator makes no request. | 19 | | |
| Button | Authenticate this payment | | Payment initiated | |
| Secondary button | Leave without authenticating | | Payment not submitted | |

## Screen: Payment initiated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show result |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The bank accepted initiation. Execution and settlement are not confirmed. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment initiated | 10 | | |
| Data row | Payment — GBP 25.00 to Example Energy | | | Variant is SCA exemption |
| Data row | Payment — GBP 8.00 to savings ending 5678 | | | Variant is Sweeping access |
| Data row | Payment — GBP 24.00 to Example Supplies | | | Variant is Delegated SCA |
| Text | The bank applied an available exemption. | 8 | | Variant is SCA exemption |
| Text | The bank applied the Trusted Beneficiary exemption. | 8 | | Variant is Sweeping access |
| Data row | Payment ID — DEMO-PAY-1042 | | | |
| Data row | Settlement — Not confirmed | | | |
| Button | Start again | | Restart | |

## Screen: Payment rejected

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show result |
| Source | Illustrative variation |
| Outcome | Rejected |
| Outcome summary | The payment did not meet the consent conditions. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment not initiated | 10 | | |
| Text | GBP 40.00 exceeds the GBP 30.00 per-payment limit. | 7 | | Scenario is Above per-payment limit |
| Text | The resulting GBP 110.00 calendar-month total exceeds the GBP 100.00 limit. | 7 | | Scenario is Above cumulative limit |
| Text | The resulting GBP 19.00 October total exceeds the GBP 17.00 prorated limit. | 7 | | Scenario is Above prorated limit |
| Text | The bank rejected the instruction because consent was revoked before the attempt. | 7 | | Scenario is Consent revoked |
| Button | Start again | | Restart | |

## Screen: Additional authentication required

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show result |
| Source | Illustrative variation |
| Outcome | Failed |
| Outcome summary | The bank required authentication. No payment was initiated. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not initiated | 10 | |
| Text | The bank required SCA. The unattended attempt could not complete it. | 8 | |
| Button | Start again | | Restart |

## Screen: Payment not submitted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show result |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | Authentication was incomplete. The provider submitted no instruction. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not submitted | | |
| Text | You did not complete authentication for this amount and payee. | 9 | |
| Button | Start again | | Restart |