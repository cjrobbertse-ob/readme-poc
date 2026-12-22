---
title: 'Wireframes: VRP Payments with SCA Exemption'
excerpt: >-
  Configure VRP consent and simulate later payments that proceed, fail consent
  checks or require authentication.
hidden: true
---
Simulate setting up VRP consent with bank authentication, then follow one later payment. The two sets of published markers are kept distinct: payment markers 101–104 map to published payment items 1–4. No real consent, authentication or payment occurs.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | VRP Payments with SCA exemption |
| Service | VRP |
| Guidance page | vrp-payments-with-an-sca-exemption |
| Start screen | Set consent parameters |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Configure and review consent | PISP |
| Authenticate consent | ASPSP |
| Initiate later payment | PISP |
| Show initiation status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Account selection | At PISP | Yes | Select the sample account before giving consent. |
| Account selection | At bank | | Select the account during the bank’s consent journey. |
| Scenario | Eligible payment | Yes | Within the consent limits; the bank applies an available exemption. |
| Scenario | Above per-payment limit | | GBP 40.00 exceeds the GBP 30.00 maximum per payment. |
| Scenario | Above cumulative limit | | GBP 25.00 is below the per-payment maximum, but would take the calendar-month total from GBP 85.00 to GBP 110.00. |
| Scenario | Consent revoked | | The customer revoked consent before the later payment. |
| Scenario | Bank requires SCA | | The bank exceptionally requires SCA; this unattended attempt does not initiate. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Redirect to bank | Continue | Account selection is At bank | Choose account at bank |
| Later payment | Simulate later attempt | Scenario is Above per-payment limit | Payment rejected |
| Later payment | Simulate later attempt | Scenario is Above cumulative limit | Payment rejected |
| Later payment | Simulate later attempt | Scenario is Consent revoked | Payment rejected |
| Later payment | Simulate later attempt | Scenario is Bank requires SCA | Additional authentication required |

## Screen: Set consent parameters

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Configure and review consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Set rules for recurring payments | | | |
| Data row | Fixed payee — Example Energy | 1 | | |
| Data row | Maximum per payment — GBP 30.00 | | | |
| Data row | Cumulative limits — GBP 100.00 per calendar month and GBP 900.00 per calendar year | | | |
| Data row | Duration — Ongoing until revoked | | | |
| Text | This example uses prefilled limits. The guidance requires the customer to be able to set or edit them in a live journey. | | | |
| Account list | [ASPSP] current account — ending 1234 | 2 | | Account selection is At PISP |
| Data row | Debit account — choose at [ASPSP] | 2 | | Account selection is At bank |
| Button | Review VRP consent | | Give consent | |

## Screen: Give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Configure and review consent |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review your variable recurring payment consent | | | |
| Text | Allow [TPP name] to initiate recurring payments to Example Energy within the agreed limits. | 3 | | |
| Data row | Fixed payee — Example Energy | 4 | | |
| Data row | Maximum per payment — GBP 30.00 | | | |
| Data row | Cumulative limits — GBP 100.00 per calendar month and GBP 900.00 per calendar year | | | |
| Data row | Duration — Ongoing until revoked | | | |
| Data row | Debit account — [ASPSP] current account ending 1234 | | | Account selection is At PISP |
| Data row | Debit account — choose at [ASPSP] | | | Account selection is At bank |
| Link | View sample terms | 5 | Sample terms | |
| Text | We’ll send you to [ASPSP] to authenticate this consent. | 6 | | |
| Button | Agree and go to [ASPSP] | | Redirect to bank | |

## Screen: Sample terms

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Configure and review consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Sample recurring payment terms | 5 | |
| Text | [TPP name] can initiate payments only to the fixed payee and within the agreed limits. You can revoke this consent. These terms are part of the simulation. | | |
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
| Button | Continue to simulate the redirect | | Review consent at bank |

## Screen: Choose account at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose the account to pay from | 8 | |
| Account list | [ASPSP] current account — ending 1234 | | |
| Button | Confirm account | | Review consent at bank |

## Screen: Review consent at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your consent with [ASPSP] | 9 | |
| Data row | Fixed payee — Example Energy | | |
| Data row | Debit account — ending 1234 | | |
| Data row | Maximum per payment — GBP 30.00 | | |
| Data row | Cumulative limits — GBP 100.00 per calendar month and GBP 900.00 per calendar year | | |
| Data row | Duration — Ongoing until revoked | | |
| Text | Review the rules before starting authentication. | 12 | |
| Button | Continue to authentication | | Authenticate consent |

## Screen: Authenticate consent

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate your VRP consent | | |
| Biometric | Simulated strong customer authentication is required for consent setup. Do not enter real credentials. | 13 | |
| Button | Authenticate consent | | Return to PISP |

## Screen: Return to PISP

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Initiate later payment |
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
| Stage | Initiate later payment |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | VRP consent set up | 15 | |
| Data row | Consent ID — DEMO-VRP-1042 | | |
| Text | The bank confirmed the consent. No payment has been initiated yet. | | |
| Button | Simulate a later payment | | Later payment |

## Screen: Later payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Initiate later payment |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Simulate the PISP’s later payment attempt | | | |
| Data row | Fixed payee — Example Energy | | | |
| Data row | Amount — GBP 25.00 | | | Scenario is Eligible payment |
| Data row | Amount — GBP 40.00 | | | Scenario is Above per-payment limit |
| Data row | Amount — GBP 25.00; already paid this calendar month: GBP 85.00 | | | Scenario is Above cumulative limit |
| Data row | Amount — GBP 25.00; consent revoked since setup | | | Scenario is Consent revoked |
| Data row | Amount — GBP 25.00 | | | Scenario is Bank requires SCA |
| Text | The PISP can request a funds check before payment. This example does not perform one; availability never overrides consent limits or guarantees execution. | 101 | | |
| Button | Simulate later attempt | | Payment initiated | |

## Screen: Payment initiated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show initiation status |
| Outcome | Success |
| Outcome summary | The bank applied an available exemption and accepted initiation. Execution and settlement are not confirmed. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment initiated | 104 | |
| Data row | Payment — GBP 25.00 to Example Energy | | |
| Data row | Payment ID — DEMO-PAY-1042 | | |
| Data row | Authentication — Bank applied an available exemption; no new customer authentication | 103 | |
| Data row | Execution status — Not confirmed | | |
| Button | Start again | | Restart |

## Screen: Payment rejected

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show initiation status |
| Outcome | Failed |
| Outcome summary | The bank rejected initiation because the payment did not meet the consent conditions. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment not initiated | 104 | | |
| Text | The bank rejected GBP 40.00 because the maximum per payment is GBP 30.00. | 102 | | Scenario is Above per-payment limit |
| Text | The bank rejected GBP 25.00 because it would take the calendar-month total to GBP 110.00, above the GBP 100.00 limit. | 102 | | Scenario is Above cumulative limit |
| Text | The bank rejected the payment because the consent was revoked before the attempt. | 102 | | Scenario is Consent revoked |
| Button | Start again | | Restart | |

## Screen: Additional authentication required

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show initiation status |
| Source | Illustrative variation |
| Outcome | Failed |
| Outcome summary | The bank required additional authentication. No payment was initiated in this unattended attempt. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not initiated: bank requires authentication | 104 | |
| Text | The bank exceptionally requires SCA for this payment. The unattended attempt cannot complete the required authentication. | 103 | |
| Button | Start again | | Restart |