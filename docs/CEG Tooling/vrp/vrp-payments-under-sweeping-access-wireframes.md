---
title: 'Wireframes: VRP Payments under Sweeping Access'
excerpt: >-
  Configure a sweeping consent with a partial first month and simulate later
  payment outcomes.
hidden: true
---
Simulate setting up a sweeping consent and attempting a later payment during its first partial calendar month. The example uses fixed sample values and makes no real funds check or payment.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | VRP Payments under Sweeping Access |
| Service | VRP |
| Guidance page | vrp-payments-under-sweeping-access |
| Start screen | Set up sweep |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Set up consent | PISP |
| Authenticate consent | ASPSP |
| Attempt sweep | PISP |
| Show initiation status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Account selection | At PISP | Yes | Choose the sample debit account at the payment provider. |
| Account selection | At bank | | Choose the debit account at the bank. |
| Scenario | Within prorated limit | Yes | GBP 8.00 plus GBP 5.00 already swept is within the GBP 17.00 October limit. |
| Scenario | Above prorated limit | | GBP 14.00 plus GBP 5.00 already swept exceeds the GBP 17.00 October limit, even though it is within the per-payment cap. |
| Scenario | Consent revoked | | Before the later attempt, the customer revoked consent at the bank. |
| Scenario | Bank requires SCA | | The bank exceptionally requires authentication; the unattended attempt does not initiate. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Redirect to bank | Continue | Account selection is At bank | Choose account at bank |
| Later sweep | Simulate sweep | Scenario is Above prorated limit | Sweep rejected |
| Later sweep | Simulate sweep | Scenario is Consent revoked | Sweep rejected |
| Later sweep | Simulate sweep | Scenario is Bank requires SCA | Authentication required |

## Screen: Set up sweep

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Set up transfers to your savings account | | | |
| Data row | Destination — Your savings account ending 5678 | 1 | | |
| Data row | Maximum per payment — GBP 15.00 | | | |
| Data row | Cumulative limits — GBP 31.00 per calendar month and GBP 100.00 per consent-aligned year | 10 | | |
| Data row | Start and duration — From 15 October 2027 until revoked | | | |
| Text | The October cap is GBP 17.00 because 17 of its 31 days are eligible, including 15 October. Later full months use GBP 31.00. | | | |
| Text | This example uses prefilled values. In a live journey you can enter or edit the consent parameters. | | | |
| Account list | [ASPSP] current account — ending 1234 | 2 | | Account selection is At PISP |
| Data row | Debit account — Choose at [ASPSP] | 2 | | Account selection is At bank |
| Button | Review sweeping consent | | Give consent | |

## Screen: Give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review your sweeping consent | | | |
| Text | Allow [TPP name] to initiate recurring transfers to your savings account within the agreed limits. | 3 | | |
| Data row | Destination — Your savings account ending 5678 | 4 | | |
| Data row | Maximum per payment — GBP 15.00 | | | |
| Data row | Cumulative limits — GBP 17.00 for the first partial month, then GBP 31.00 per full month; GBP 100.00 per consent-aligned year | | | |
| Data row | Start and duration — From 15 October 2027 until revoked | | | |
| Data row | Debit account — [ASPSP] current account ending 1234 | | | Account selection is At PISP |
| Data row | Debit account — Choose at [ASPSP] | | | Account selection is At bank |
| Link | View sample terms | 5 | Sample terms | |
| Text | We’ll send you to [ASPSP] to authenticate this consent. | 6 | | |
| Button | Agree and go to [ASPSP] | | Redirect to bank | |

## Screen: Sample terms

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Sample sweeping terms | 5 | |
| Text | [TPP name] can initiate transfers only to the agreed destination and within the consent limits. You can revoke consent at your bank. | | |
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
| Button | Continue to simulate the redirect | | Authenticate consent |

## Screen: Choose account at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose the account to sweep from | 8 | |
| Account list | [ASPSP] current account — ending 1234 | | |
| Button | Confirm debit account | | Authenticate consent |

## Screen: Authenticate consent

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review and authenticate your sweeping consent | 9 | |
| Data row | Debit and destination accounts — Current account ending 1234 to savings account ending 5678 | | |
| Data row | Maximum per payment — GBP 15.00 | | |
| Data row | Cumulative limits — GBP 17.00 for the first partial month, then GBP 31.00 per full month; GBP 100.00 per consent-aligned year | | |
| Data row | Start and duration — From 15 October 2027 until revoked | | |
| Text | In this example, we’ll add your savings account to Trusted Beneficiaries for eligible sweeps. | 12 | |
| Text | Review these details before starting authentication. | 13 | |
| Biometric | Simulated SCA is required for consent setup. Do not enter real credentials. | 14 | |
| Button | Authenticate consent | | Return to PISP |

## Screen: Return to PISP

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Attempt sweep |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 15 | |
| Button | Continue to simulate the return | | Consent set up |

## Screen: Consent set up

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Attempt sweep |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Sweeping consent set up | 16 | |
| Data row | Consent ID — DEMO-SWEEP-1042 | | |
| Text | Setup alone does not initiate a payment. The next screen simulates a separate, later attempt. | | |
| Button | View later sweep | | Later sweep |

## Screen: Later sweep

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Attempt sweep |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Simulate a sweep during October | | | |
| Data row | Destination — Your savings account ending 5678 | | | |
| Data row | Amount — GBP 8.00 | | | Scenario is Within prorated limit |
| Data row | Amount — GBP 14.00 | | | Scenario is Above prorated limit |
| Data row | Amount — GBP 8.00; consent revoked at the bank | | | Scenario is Consent revoked |
| Data row | Amount — GBP 8.00 | | | Scenario is Bank requires SCA |
| Data row | Already swept this calendar month — GBP 5.00 of GBP 17.00 | | | |
| Text | The PISP can request confirmation of funds before initiating a sweep. The simulator does not make this request. A Yes would not override the consent limits. | 101 | | |
| Button | Simulate sweep | | Sweep initiated | |

## Screen: Sweep initiated

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show initiation status |
| Outcome | Success |
| Outcome summary | The bank accepted initiation of the sample sweep. Execution and settlement are not confirmed. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Sweep initiated | 104 | |
| Data row | Payment — GBP 8.00 to savings account ending 5678 via Faster Payments | | |
| Data row | Payment ID — DEMO-PAY-1042 | | |
| Data row | Authentication — Bank applied the Trusted Beneficiary exemption | 103 | |
| Data row | Execution status — Not confirmed | | |
| Button | Start again | | Restart |

## Screen: Sweep rejected

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show initiation status |
| Outcome | Failed |
| Outcome summary | The bank rejected initiation because the proposed sweep did not meet the consent conditions. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Sweep not initiated | 104 | | |
| Text | This payment would take the October total to GBP 19.00, above the first-period limit of GBP 17.00. | 102 | | Scenario is Above prorated limit |
| Text | The bank rejected the sweep because the consent was revoked. | 102 | | Scenario is Consent revoked |
| Button | Start again | | Restart | |

## Screen: Authentication required

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show initiation status |
| Source | Illustrative variation |
| Outcome | Failed |
| Outcome summary | The bank required SCA. The unattended attempt did not initiate. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Sweep not initiated: bank requires authentication | 104 | |
| Text | The bank exceptionally requires SCA for this sweep. No authentication was completed in this unattended attempt. | 103 | |
| Button | Start again | | Restart |