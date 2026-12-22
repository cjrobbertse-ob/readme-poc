---
title: 'Wireframes: International Payments'
excerpt: >-
  Configure screens, routes and guidance markers for a simulated single euro
  SEPA payment.
hidden: true
---
Configure a simulated single euro SEPA payment. All accounts, rates, fees and amounts are demonstration data. The simulator does not submit a payment or use live exchange rates.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | International Payments |
| Service | PIS |
| Guidance page | international-payments |
| Start screen | Set up payment |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Set up payment | PISP |
| Give consent | PISP |
| Authenticate and review | ASPSP |
| Show payment status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Bank quote | Indicative rate | Yes | The bank labels the rate and total debit as estimates. |
| Bank quote | Firm quote | | The bank displays a sample validity period and the total debit including the fee. |
| Payment details | Complete | Yes | The bank already has the payment details it needs. |
| Payment details | Missing beneficiary address | | The bank asks for a sample beneficiary address before completing authentication. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Redirect to bank | Continue | Payment details is Missing beneficiary address | Complete payment details |

## Screen: Set up payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Set up payment |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Send a euro payment | | |
| Data row | Send — EUR 100.00 | 1 | |
| Data row | Destination — France | | |
| Data row | Route and priority — SEPA, standard | | |
| Data row | Payee — Example Atelier | | |
| Data row | Payee IBAN — FR76 0000 0000 0000 0000 0000 000 (demo only) | | |
| Data row | Reference — INV-1042 | | |
| Data row | Indicative exchange rate — GBP 1 = EUR 1.20 | 2 | |
| Account list | [ASPSP] GBP current account — ending 1234 | 4 | |
| Button | Review payment | | Give consent |

## Screen: Give consent

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Give consent |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Review your euro payment | 5 | |
| Data row | Amount and destination — EUR 100.00 to France | | |
| Data row | Route and priority — SEPA, standard | | |
| Data row | Payee — Example Atelier | | |
| Data row | Payee IBAN — FR76 0000 0000 0000 0000 0000 000 (demo only) | | |
| Data row | Reference — INV-1042 | | |
| Data row | Pay from — [ASPSP] GBP current account ending 1234 | | |
| Data row | Indicative exchange rate — GBP 1 = EUR 1.20 | | |
| Text | We’ll send you to [ASPSP] to review the exchange rate and charges before you commit. | 6 | |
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
| Title | Taking you to [ASPSP] | 7 | |
| Button | Continue to simulate the redirect | | Authenticate |

## Screen: Complete payment details

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Add the beneficiary address | 9 | |
| Text | The bank needs the payee’s address to complete this example payment. Do not enter a real address. | | |
| Data row | Sample address — 10 Example Street, Paris, France | | |
| Button | Use the sample address | | Authenticate |

## Screen: Authenticate

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate with [ASPSP] | | |
| Text | Send EUR 100.00 to Example Atelier. | | |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 8 | |
| Button | Authenticate | | Review at bank |

## Screen: Review at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and review |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Check the exchange rate and charges | 14 | | |
| Data row | Payment — EUR 100.00 to Example Atelier, France | 9 | | |
| Data row | Beneficiary address — 10 Example Street, Paris, France | | | Payment details is Missing beneficiary address |
| Data row | Indicative exchange rate — GBP 1 = EUR 1.20; final rate may differ | 10 | | Bank quote is Indicative rate |
| Data row | Firm exchange rate — GBP 1 = EUR 1.25; valid for 60 seconds from quote display (illustrative, no live timer) | 10 | | Bank quote is Firm quote |
| Data row | Bank charge — GBP 2.00 | 11 | | |
| Data row | Estimated total debit including charge — GBP 85.33 | 12 | | Bank quote is Indicative rate |
| Data row | Total debit including charge — GBP 82.00 | 12 | | Bank quote is Firm quote |
| Text | Select Proceed to commit to the payment. Select Cancel to return without submitting it. | 13 | | |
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
| Title | Returning you to [TPP name] | 15 | |
| Button | Continue to simulate the return | | Payment submitted |

## Screen: Payment submitted

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment submitted | 16 | |
| Data row | Payment ID — DEMO-INT-1042 | | |
| Data row | Actual exchange rate reported by the bank — GBP 1 = EUR 1.25 | | |
| Data row | Total debit including GBP 2.00 charge — GBP 82.00 | | |
| Data row | Latest bank status — Accepted for processing; not confirmed settled | 18 | |
| Text | You can choose whether we save the account details you supplied for future payments in this service. | 17 | |
| Button | Finish without saving | | Journey complete |
| Button | Agree to save details | | Sample details saved |

## Screen: Journey complete

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Outcome | Success |
| Outcome summary | The bank accepted the sample payment for processing. The PISP did not save the account details. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Finished without saving account details | | |
| Button | Start again | | Restart |

## Screen: Sample details saved

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The bank accepted the sample payment for processing. This screen simulates consent to save details; it does not store real account data. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Account details saved in this simulation | | |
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
| Title | Returning you to [TPP name] | 15 | |
| Button | Continue to simulate the return | | Payment cancelled |

## Screen: Payment cancelled

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | The customer cancelled at the bank. No payment was submitted. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Payment not submitted | | |
| Button | Start again | | Restart |