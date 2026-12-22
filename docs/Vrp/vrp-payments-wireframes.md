---
title: 'Wireframes: Variable Recurring Payments'
excerpt: >-
  Configure one interactive VRP journey with three variants and their account
  and payment options.
---
Configure one simulated variable recurring payment (VRP) journey with three variants. The screens use sample data and do not authenticate anyone, check funds, or send payments.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Variable Recurring Payments |
| Service | VRP |
| Guidance page | vrp-payments |
| Start screen | Set consent parameters |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Set up consent | PISP |
| Authenticate consent | ASPSP |
| Prepare later payment | PISP |
| Show payment result | PISP |

## Options

| Option | Choice | Default | Available when | Description |
| --- | --- | --- | --- | --- |
| Variant | SCA exemption | Yes | | Bank SCA at setup; an eligible later payment may use an exemption. |
| Variant | Sweeping access | | | Sweep between accounts you hold; test a partial calendar month. |
| Variant | Delegated SCA | | | Authenticate the consent at the bank and each later payment at the PISP. |
| Account selection | At PISP | Yes | Variant is SCA exemption or Sweeping access | Choose the account before giving consent. |
| Account selection | At bank | | | Choose the account during the bank journey. |
| Scenario | Eligible payment | Yes | Variant is SCA exemption | Bank applies an available exemption. |
| Scenario | Within prorated limit | | Variant is Sweeping access | GBP 8.00 plus GBP 5.00 is within the GBP 17.00 cap. |
| Scenario | Within limits | | Variant is Delegated SCA | Authenticate GBP 24.00 in session before the bank accepts it. |
| Scenario | Above per-payment limit | | Variant is SCA exemption or Delegated SCA | GBP 40.00 exceeds the GBP 30.00 per-payment cap. |
| Scenario | Above cumulative limit | | Variant is SCA exemption | GBP 25.00 brings the monthly total to GBP 110.00. |
| Scenario | Above prorated limit | | Variant is Sweeping access | GBP 14.00 brings the October total to GBP 19.00. |
| Scenario | Consent revoked | | | The bank rejects the later payment. |
| Scenario | Bank requires SCA | | Variant is SCA exemption or Sweeping access | The unattended attempt cannot complete bank SCA. |
| Scenario | Authentication incomplete | | Variant is Delegated SCA | Incomplete delegated authentication means no instruction is submitted. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Redirect to bank | Continue | Account selection is At bank | Choose account at bank |
| Consent set up | View later payment | Variant is Delegated SCA | Specify payee |
| Later unattended payment | Simulate later attempt | Scenario is Bank requires SCA | Bank authentication required |
| Later unattended payment | Simulate later attempt | Scenario is Above per-payment limit or Above cumulative limit or Above prorated limit or Consent revoked | Payment rejected |
| Authenticate later payment | Authenticate this payment | Scenario is Authentication incomplete | Payment not submitted |
| Authenticate later payment | Authenticate this payment | Scenario is Above per-payment limit or Consent revoked | Payment rejected |

## Screen: Set consent parameters

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Set rules for recurring payments | 1 | | |
| Data row | Fixed payee — Example Energy | | | Variant is SCA exemption |
| Data row | Destination — Your savings account ending 5678 | | | Variant is Sweeping access |
| Data row | Maximum per payment — GBP 30.00 | | | Variant is not Sweeping access |
| Data row | Cumulative caps — GBP 100.00 per calendar month and GBP 900.00 per calendar year | | | Variant is not Sweeping access |
| Data row | Maximum per payment — GBP 15.00 | | | Variant is Sweeping access |
| Data row | Cumulative caps — GBP 17.00 in the first partial month, GBP 31.00 per full month and GBP 100.00 per consent-aligned year | 10 | | Variant is Sweeping access |
| Data row | Duration — From 15 October 2027 until revoked | | | Variant is Sweeping access |
| Data row | Duration — Ongoing until revoked | | | Variant is SCA exemption |
| Data row | Duration — Until 31 December 2027 | | | Variant is Delegated SCA |
| Text | Live journeys let customers edit consent parameters. This simulation uses fixed values. | | | |
| Account list | [ASPSP] current account — ending 1234 | 2 | | Account selection is At PISP |
| Data row | Debit account — Choose at [ASPSP] | 2 | | Account selection is At bank |
| Button | Review VRP consent | | Give consent | |

## Screen: Give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review your VRP consent | 4 | | |
| Text | Allow [TPP name] to initiate recurring payments to Example Energy within your agreed limits. | 3 | | Variant is SCA exemption |
| Text | Allow [TPP name] to initiate recurring transfers to your savings account ending 5678 within your agreed limits. | 3 | | Variant is Sweeping access |
| Text | Allow [TPP name] to initiate recurring payments within your agreed limits. Authenticate each later payment separately. | 3 | | Variant is Delegated SCA |
| Data row | Limits — GBP 30.00 per payment, GBP 100.00 per calendar month and GBP 900.00 per calendar year | | | Variant is not Sweeping access |
| Data row | Limits — GBP 15.00 per payment, GBP 17.00 in October, GBP 31.00 per full month and GBP 100.00 per consent-aligned year | | | Variant is Sweeping access |
| Data row | Duration — From 15 October 2027 until revoked | | | Variant is Sweeping access |
| Data row | Duration — Ongoing until revoked | | | Variant is SCA exemption |
| Data row | Duration — Until 31 December 2027 | | | Variant is Delegated SCA |
| Data row | Debit account — [ASPSP] current account ending 1234 | | | Account selection is At PISP |
| Data row | Debit account — Choose at [ASPSP] | | | Account selection is At bank |
| Link | View sample terms | 5 | Sample terms | |
| Text | We’ll send you to [ASPSP] to authenticate consent. | 6 | | |
| Button | Agree and go to [ASPSP] | | Redirect to bank | |

## Screen: Sample terms

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Sample terms | | |
| Text | Payments must stay within your consent limits. You can revoke consent at your bank. | | |
| Button | Return to consent | | Back |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate consent |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | 7 | |
| Button | Continue to simulate the redirect | | Review consent at bank |

## Screen: Choose account at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose your debit account | 8 | |
| Account list | [ASPSP] current account — ending 1234 | | |
| Button | Confirm account | | Review consent at bank |

## Screen: Review consent at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review consent with [ASPSP] | 9 | | |
| Data row | Debit account — Current account ending 1234 | | | |
| Data row | Fixed payee — Example Energy | | | Variant is SCA exemption |
| Data row | Destination — Your savings account ending 5678 | | | Variant is Sweeping access |
| Data row | Limits — GBP 30.00 per payment, GBP 100.00 per calendar month and GBP 900.00 per calendar year | | | Variant is not Sweeping access |
| Data row | Limits — GBP 15.00 per payment, GBP 17.00 in October, GBP 31.00 per full month and GBP 100.00 per consent-aligned year | | | Variant is Sweeping access |
| Data row | Duration — From 15 October 2027 until revoked | | | Variant is Sweeping access |
| Data row | Duration — Ongoing until revoked | | | Variant is SCA exemption |
| Data row | Duration — Until 31 December 2027 | | | Variant is Delegated SCA |
| Text | We’ll add your savings account to Trusted Beneficiaries for eligible sweeps. | 16 | | Variant is Sweeping access |
| Text | Review your details before starting authentication. | 12 | | |
| Button | Continue to authentication | | Authenticate consent | |

## Screen: Authenticate consent

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate your consent | | |
| Biometric | Simulated bank SCA for consent setup. Do not enter real credentials. | 13 | |
| Button | Authenticate consent | | Return to PISP |

## Screen: Return to PISP

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Prepare later payment |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 14 | |
| Button | Continue to simulate the return | | Consent set up |

## Screen: Consent set up

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Prepare later payment |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | VRP consent set up | 15 | |
| Data row | Consent ID — DEMO-VRP-1042 | | |
| Text | The bank confirmed consent. No payment has been initiated. | | |
| Button | View later payment | | Later unattended payment |

## Screen: Later unattended payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Prepare later payment |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Simulate a later unattended payment | | | |
| Data row | Fixed payee — Example Energy | | | Variant is SCA exemption |
| Data row | Destination — Your savings account ending 5678 | | | Variant is Sweeping access |
| Data row | Amount — GBP 25.00 | | | Variant is SCA exemption and Scenario is not Above per-payment limit |
| Data row | Amount — GBP 40.00 | | | Scenario is Above per-payment limit |
| Data row | Already paid this month — GBP 85.00 | | | Scenario is Above cumulative limit |
| Data row | Amount — GBP 8.00 | | | Variant is Sweeping access and Scenario is not Above prorated limit |
| Data row | Amount — GBP 14.00 | | | Scenario is Above prorated limit |
| Data row | Already swept in October — GBP 5.00 of GBP 17.00 | | | Variant is Sweeping access |
| Text | Confirmation of Funds may be requested before initiation. The simulator does not run a funds check. | 101 | | |
| Button | Simulate later attempt | | Payment initiated | |

## Screen: Specify payee

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Prepare later payment |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Specify the payee for this payment | 201 | |
| Data row | Payee — Example Supplies | | |
| Data row | Sample sort code and account number — 00-00-00 / 00000000 (demo only) | | |
| Button | Use the sample payee | | Authenticate later payment |

## Screen: Authenticate later payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Prepare later payment |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Verify and authenticate this payment | 202 | | |
| Data row | Payee — Example Supplies | | | |
| Data row | Payee account — 00-00-00 / 00000000 (demo only) | | | |
| Data row | Debit account — Ending 1234 | | | |
| Data row | Amount — GBP 24.00 | | | Scenario is not Above per-payment limit |
| Data row | Amount — GBP 40.00 | | | Scenario is Above per-payment limit |
| Data row | Reference — INV-1042 | | | |
| Biometric | Simulated delegated SCA binds approval to this amount and payee. Do not enter real credentials. | 203 | | |
| Text | The PISP can request Confirmation of Funds before submission. No real check is made. | 204 | | |
| Button | Authenticate this payment | | Payment initiated | |
| Secondary button | Leave without authenticating | | Payment not submitted | |

## Screen: Payment initiated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment result |
| Outcome | Success |
| Outcome summary | The bank accepted initiation. Execution and settlement are not confirmed. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment initiated | 104 | | Variant is SCA exemption |
| Title | Sweep initiated | 104 | | Variant is Sweeping access |
| Title | Payment initiated | 206 | | Variant is Delegated SCA |
| Data row | Payment — GBP 25.00 to Example Energy | | | Variant is SCA exemption |
| Data row | Payment — GBP 8.00 to your savings account via Faster Payments | | | Variant is Sweeping access |
| Data row | Payment — GBP 24.00 to Example Supplies via Faster Payments | | | Variant is Delegated SCA |
| Data row | Authentication — Bank applied an available exemption | 103 | | Variant is SCA exemption |
| Data row | Authentication — Bank applied the Trusted Beneficiary exemption | 103 | | Variant is Sweeping access |
| Data row | Payment ID — DEMO-PAY-1042 | | | |
| Text | Execution and settlement are not confirmed. | | | |
| Button | Start again | | Restart | |

## Screen: Payment rejected

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment result |
| Outcome | Rejected |
| Outcome summary | The bank rejected the payment under the consent rules. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment not initiated | 104 | | Variant is SCA exemption |
| Title | Sweep not initiated | 104 | | Variant is Sweeping access |
| Title | Payment not initiated | 206 | | Variant is Delegated SCA |
| Text | GBP 40.00 exceeds the GBP 30.00 per-payment cap. | 102 | | Variant is SCA exemption and Scenario is Above per-payment limit |
| Text | GBP 85.00 plus GBP 25.00 totals GBP 110.00, above the GBP 100.00 monthly cap. | 102 | | Scenario is Above cumulative limit |
| Text | GBP 5.00 plus GBP 14.00 totals GBP 19.00, above the GBP 17.00 October cap. | 102 | | Scenario is Above prorated limit |
| Text | The bank rejected the attempt because consent was revoked. | 102 | | Variant is not Delegated SCA and Scenario is Consent revoked |
| Text | The authenticated payment exceeded the GBP 30.00 per-payment cap. | 205 | | Variant is Delegated SCA and Scenario is Above per-payment limit |
| Text | The bank rejected the authenticated payment because consent was revoked. | 205 | | Variant is Delegated SCA and Scenario is Consent revoked |
| Button | Start again | | Restart | |

## Screen: Bank authentication required

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment result |
| Source | Illustrative variation |
| Outcome | Failed |
| Outcome summary | The bank requires SCA. The unattended attempt did not initiate. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Bank authentication required — not initiated | 104 | |
| Text | The bank exceptionally required SCA, which the unattended attempt could not complete. | 103 | |
| Button | Start again | | Restart |

## Screen: Payment not submitted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment result |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | Delegated authentication was not completed. No instruction was sent to the bank. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not submitted | | |
| Text | Authentication was not completed for this amount and payee. | 203 | |
| Button | Start again | | Restart |