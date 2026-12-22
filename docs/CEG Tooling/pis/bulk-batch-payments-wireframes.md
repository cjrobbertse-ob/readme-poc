---
title: 'Wireframes: Bulk / Batch Payments'
excerpt: >-
  Configure bulk and batch payment-file screens, conditions, routes and guidance
  markers.
hidden: true
---
Configure four simulated payment-file journeys: complete bulk, bulk with a missing debit account, complete batch, and batch with missing shared scheme and date. All values are sample data; this journey does not upload a real file or submit payments.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Bulk / Batch Payments |
| Service | PIS |
| Guidance page | bulk-batch-payments |
| Start screen | Payment file |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Review payment file | PISP |
| Give consent | PISP |
| Authenticate and review | ASPSP |
| Show payment status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Scenario | Complete bulk | Yes | The file supplies one debit account and a shared scheme and date. |
| Scenario | Bulk missing debit account | | Select the debit account at the bank after authentication. |
| Scenario | Complete batch | | The file supplies two debit accounts and dates that differ by payment. |
| Scenario | Batch missing shared scheme and date | | Both debit accounts are in the file. Supply one scheme and date for all payments after authentication. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Authenticate | Authenticate | Scenario is Bulk missing debit account | Select bulk debit account |
| Authenticate | Authenticate | Scenario is Batch missing shared scheme and date | Add shared batch details |

## Screen: Payment file

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Review payment file |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Load a sample supplier payment file | | | |
| Data row | File reference — SUPPLIERS-1042 | 1 | | |
| Data row | Total and count — GBP 300.00 across 2 payments | | | |
| Data row | Debit account — ending 1234; from the file | 2 | | Scenario is Complete bulk |
| Data row | Debit account — choose at [ASPSP] | 2 | | Scenario is Bulk missing debit account |
| Data row | Debit accounts — ending 1234 and 5678; from the file | 2 | | Scenario is Complete batch |
| Data row | Debit accounts — ending 1234 and 5678; from the file | 2 | | Scenario is Batch missing shared scheme and date |
| Data row | Scheme and date — Faster Payments; 15 June 2027 for both | 3 | | Scenario is Complete bulk |
| Data row | Scheme and date — Faster Payments; 15 June 2027 for both | 3 | | Scenario is Bulk missing debit account |
| Data row | Scheme and dates — Faster Payments; 15 and 16 June 2027 | 3 | | Scenario is Complete batch |
| Data row | Scheme and date — choose one scheme and date for both payments at [ASPSP] | 3 | | Scenario is Batch missing shared scheme and date |
| Button | Use sample file and review | | Give consent | |

## Screen: Give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Give consent |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review and consent to the payment instructions | 4 | | |
| Data row | File reference — SUPPLIERS-1042 | | | |
| Data row | Total and count — GBP 300.00 across 2 payments | | | |
| Data row | Debit account — [ASPSP] account ending 1234 | | | Scenario is Complete bulk |
| Data row | Debit account — choose at [ASPSP] | | | Scenario is Bulk missing debit account |
| Data row | Debit accounts — [ASPSP] accounts ending 1234 and 5678 | | | Scenario is Complete batch |
| Data row | Debit accounts — [ASPSP] accounts ending 1234 and 5678 | | | Scenario is Batch missing shared scheme and date |
| Data row | Scheme and date — Faster Payments; 15 June 2027 for both | | | Scenario is Complete bulk |
| Data row | Scheme and date — Faster Payments; 15 June 2027 for both | | | Scenario is Bulk missing debit account |
| Data row | Scheme and dates — Faster Payments; 15 and 16 June 2027 | | | Scenario is Complete batch |
| Data row | Scheme and date — choose shared values at [ASPSP] | | | Scenario is Batch missing shared scheme and date |
| Text | We’ll send you to [ASPSP] to review and approve the instructions. | 5 | | |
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

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate with [ASPSP] | | |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 7 | |
| Button | Authenticate | | Review at bank |

## Screen: Select bulk debit account

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose the account for both bulk payments | 8 | |
| Account list | [ASPSP] business account — ending 1234 | | |
| Button | Confirm debit account | | Review at bank |

## Screen: Add shared batch details

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Supply one scheme and date for all batch payments | 8 | |
| Data row | Sample scheme — Faster Payments | | |
| Data row | Sample requested date — 15 June 2027 | | |
| Text | These values apply to both payments. The debit accounts are already in the file. | | |
| Button | Use these shared details | | Review at bank |

## Screen: Review at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review the payment instructions | 11 | | |
| Data row | File reference — SUPPLIERS-1042 | 9 | | |
| Data row | Total and count — GBP 300.00 across 2 payments | | | |
| Data row | Debit account — ending 1234; from the file | | | Scenario is Complete bulk |
| Data row | Debit account — ending 1234; selected at the bank | | | Scenario is Bulk missing debit account |
| Data row | Debit accounts — ending 1234 and 5678; from the file | | | Scenario is Complete batch |
| Data row | Debit accounts — ending 1234 and 5678; from the file | | | Scenario is Batch missing shared scheme and date |
| Data row | Payment 1 — GBP 100.00 to Example Supplies; Faster Payments; 15 June 2027; account ending 1234 | | | |
| Data row | Payment 2 — GBP 200.00 to Example Studio; Faster Payments; 15 June 2027; account ending 1234 | | | Scenario is Complete bulk |
| Data row | Payment 2 — GBP 200.00 to Example Studio; Faster Payments; 15 June 2027; account ending 1234 | | | Scenario is Bulk missing debit account |
| Data row | Payment 2 — GBP 200.00 to Example Studio; Faster Payments; 16 June 2027; account ending 5678 | | | Scenario is Complete batch |
| Data row | Payment 2 — GBP 200.00 to Example Studio; Faster Payments; 15 June 2027; account ending 5678 | | | Scenario is Batch missing shared scheme and date |
| Text | In this example, expected execution dates match the requested dates for each payment. | 8 | | |
| Text | Select Proceed to commit to both payments. Select Cancel to return without submitting either. | 10 | | |
| Button | Proceed | | Return after submission | |
| Button | Cancel | | Return after cancellation | |

## Screen: Return after submission

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 12 | |
| Button | Continue to simulate the return | | Instructions submitted |

## Screen: Instructions submitted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Outcome | Success |
| Outcome summary | The bank accepted the sample instructions for processing. Neither payment is confirmed settled. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment instructions submitted | 13 | |
| Data row | File reference — SUPPLIERS-1042 | | |
| Data row | Latest bank status — Accepted for processing; settlement not confirmed | 14 | |
| Button | Start again | | Restart |

## Screen: Return after cancellation

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 12 | |
| Button | Continue to simulate the return | | Instructions cancelled |

## Screen: Instructions cancelled

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | The customer cancelled at the bank. No payment instructions were submitted. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment instructions not submitted | | |
| Button | Start again | | Restart |