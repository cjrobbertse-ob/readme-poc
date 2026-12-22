---
title: 'Wireframes: VRP Payments with Delegated SCA'
excerpt: >-
  Configure consent setup at the bank and a separate delegated authentication
  for each simulated payment.
hidden: true
---
Simulate bank authentication for consent setup and a separate delegated authentication for a later payment. All details are examples; no real consent, authentication, funds check or payment takes place.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | VRP Payments with delegated SCA |
| Service | VRP |
| Guidance page | vrp-payments-with-delegated-sca |
| Start screen | Set consent limits |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Set up consent | PISP |
| Authenticate consent | ASPSP |
| Authenticate payment | PISP |
| Show payment result | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Scenario | Within limits | Yes | The bank accepts the payment after delegated authentication. |
| Scenario | Authentication incomplete | | The customer does not complete delegated authentication. No instruction is submitted. |
| Scenario | Above per-payment limit | | The bank rejects the authenticated GBP 40.00 instruction because the cap is GBP 30.00. |
| Scenario | Consent revoked | | The bank rejects the authenticated instruction because the customer revoked the consent at the bank. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Review and authenticate payment | Authenticate this payment | Scenario is Authentication incomplete | Payment not submitted |
| Review and authenticate payment | Authenticate this payment | Scenario is Above per-payment limit | Payment rejected |
| Review and authenticate payment | Authenticate this payment | Scenario is Consent revoked | Payment rejected |

## Screen: Set consent limits

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Set limits for variable recurring payments | 1 | |
| Data row | Maximum per payment — GBP 30.00 | | |
| Data row | Periodic limits — GBP 100.00 per calendar month and GBP 900.00 per calendar year | | |
| Data row | Duration — Until 31 December 2027 | | |
| Text | The simulator uses fixed sample values. In a live journey, you can set or edit the consent parameters. | | |
| Data row | Debit account — Choose at [ASPSP] | 2 | |
| Button | Review consent | | Give consent |

## Screen: Give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your variable recurring payment consent | | |
| Text | Allow [TPP name] to initiate recurring payments within these limits. You will authenticate each payment separately. | 3 | |
| Data row | Maximum per payment — GBP 30.00 | 4 | |
| Data row | Periodic limits — GBP 100.00 per calendar month and GBP 900.00 per calendar year | | |
| Data row | Duration — Until 31 December 2027 | | |
| Data row | Debit account — Choose at [ASPSP] | | |
| Link | View sample terms | 5 | Sample terms |
| Text | We’ll send you to [ASPSP] to authenticate this consent. | 6 | |
| Button | Agree and go to [ASPSP] | | Redirect to bank |

## Screen: Sample terms

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Sample recurring payment terms | 5 | |
| Text | Each payment requires separate authentication and must be within the consent limits. You can revoke consent at your bank. | | |
| Button | Return to consent | | Give consent |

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
| Button | Continue to simulate the redirect | | Choose account |

## Screen: Choose account

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose the account to pay from | 8 | |
| Account list | [ASPSP] current account — ending 1234 | | |
| Button | Confirm account | | Authenticate consent |

## Screen: Authenticate consent

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review and authenticate your consent | 9 | |
| Data row | Debit account — ending 1234 | | |
| Data row | Maximum per payment — GBP 30.00 | | |
| Data row | Periodic limits — GBP 100.00 per calendar month and GBP 900.00 per calendar year | | |
| Data row | Duration — Until 31 December 2027 | | |
| Text | Review the details before starting authentication. | 12 | |
| Biometric | Simulated strong customer authentication for consent setup. Do not enter real credentials. | 13 | |
| Button | Authenticate consent | | Return to PISP |

## Screen: Return to PISP

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate payment |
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
| Stage | Authenticate payment |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | VRP consent set up | 15 | |
| Data row | Consent ID — DEMO-VRP-1042 | | |
| Text | The bank confirmed setup. No payment has been initiated. You must be in session to authenticate a later payment. | | |
| Button | Simulate a later payment | | Specify payee |

## Screen: Specify payee

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Authenticate payment |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Specify the payee for this payment | 101 | |
| Data row | Sample payee — Example Supplies | | |
| Data row | Sample sort code and account number — 00-00-00 / 00000000 (demo only) | | |
| Button | Use the sample payee | | Review and authenticate payment |

## Screen: Review and authenticate payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Authenticate payment |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Verify and authenticate this payment | 102 | | |
| Data row | Payee — Example Supplies | | | |
| Data row | Payee account — 00-00-00 / 00000000 (demo only) | | | |
| Data row | Debit account — ending 1234 | | | |
| Data row | Amount — GBP 24.00 | | | Scenario is Within limits |
| Data row | Amount — GBP 24.00 | | | Scenario is Authentication incomplete |
| Data row | Amount — GBP 40.00 | | | Scenario is Above per-payment limit |
| Data row | Amount — GBP 24.00 | | | Scenario is Consent revoked |
| Data row | Reference — INV-1042 | | | |
| Text | Delegated SCA binds approval to the specific amount and payee. No real credentials are used. | 103 | | |
| Text | The PISP can request Confirmation of Funds before submission. This example does not make a funds check. | 104 | | |
| Button | Authenticate this payment | | Payment initiated | |
| Secondary button | Leave without authenticating | | Payment not submitted | |

## Screen: Payment initiated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment result |
| Outcome | Success |
| Outcome summary | The bank accepted initiation of the sample authenticated payment. Settlement is not confirmed. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment initiated | 106 | |
| Data row | Payment — GBP 24.00 to Example Supplies via Faster Payments | | |
| Data row | Payment ID — DEMO-PAY-1042 | | |
| Data row | Execution and settlement — Not confirmed | | |
| Button | Start again | | Restart |

## Screen: Payment rejected

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment result |
| Outcome | Failed |
| Outcome summary | The bank rejected initiation after checking the consent. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment not initiated | 106 | | |
| Text | The bank rejected GBP 40.00 because the consent caps each payment at GBP 30.00. | 105 | | Scenario is Above per-payment limit |
| Text | The bank rejected the payment because the consent was revoked before this attempt. | 105 | | Scenario is Consent revoked |
| Button | Start again | | Restart | |

## Screen: Payment not submitted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment result |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | The customer did not complete delegated authentication, so the PISP did not submit the payment. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not submitted | | |
| Text | Authentication was not completed for this amount and payee. No instruction was sent to the bank. | 103 | |
| Button | Start again | | Restart |