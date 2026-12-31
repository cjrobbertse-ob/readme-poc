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

| Stage                                                           | Party |
| --------------------------------------------------------------- | ----- |
| Enter Account Details                                           | PISP  |
| VRP Consent Setup Information with Consent Parameters & Confirm | PISP  |
| Authentication                                                  | ASPSP |
| VRP Consent Setup Successful                                    | PISP  |
| Attempt payment                                                 | PISP  |
| Show result                                                     | PISP  |

## Options

| Option | Choice | Default | Available when | Description |
| --- | --- | --- | --- | --- |
| Variant | SCA exemption | Yes | | Later payments can use an exemption if the bank applies one. |
| Variant | Sweeping access | | | Transfer to savings within the sweeping consent. |
| Variant | Delegated SCA | | | Authenticate each later payment separately. |
| Account selection | At PISP | Yes | Variant is not Delegated SCA | Select the debit account at the payment provider. |
| Account selection | At bank | | | Select the debit account with the bank. |
| Scenario | Eligible payment | Yes | Variant is SCA exemption | The bank applies an available exemption. |
| Scenario | Above per-payment limit | | Variant is SCA exemption or Delegated SCA | The payment exceeds the per-payment limit for the selected variant. |
| Scenario | Above cumulative limit | | Variant is SCA exemption | The new monthly total would be GBP 1,010.00, above the GBP 1,000.00 limit. |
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
| Later payment | Simulate | Scenario is Above per-payment limit or Above cumulative limit or Above prorated limit or Consent revoked | Payment rejected |
| Later payment | Simulate | Scenario is Bank requires SCA | Additional authentication required |
| Authenticate payment | Authenticate this payment | Scenario is Authentication incomplete | Payment not submitted |
| Authenticate payment | Authenticate this payment | Scenario is Above per-payment limit or Consent revoked | Payment rejected |

## Screen: Configure consent

| Setting      | Value                  |
| ------------ | ---------------------- |
| Party        | PISP                   |
| Stage        | Enter Account Details  |
| Source       | Illustrative variation |
| Back allowed | No                     |

| Element      | Text                                                                                                                        | Roundel | Goes to                                                         | Show when                                                     |
| ------------ | --------------------------------------------------------------------------------------------------------------------------- | ------- | --------------------------------------------------------------- | ------------------------------------------------------------- |
| Title        | VRP Setup                                                                                                                   | 1       |                                                                 | Variant is SCA exemption                                      |
| Title        | Set up transfers to your savings account                                                                                    | 1       |                                                                 | Variant is Sweeping access                                    |
| Title        | Set limits for variable recurring payments                                                                                  | 1       |                                                                 | Variant is Delegated SCA                                      |
| Data row     | Payment to — Example Energy                                                                                                 |         |                                                                 | Variant is SCA exemption                                      |
| Data row     | Sort Code — 20-40-60                                                                                                        |         |                                                                 | Variant is SCA exemption                                      |
| Data row     | Account Number — 98765432                                                                                                   |         |                                                                 | Variant is SCA exemption                                      |
| Data row     | Reference — DF134579012                                                                                                     |         |                                                                 | Variant is SCA exemption                                      |
| Text         | Payment rules                                                                                                               | 23      |                                                                 | Variant is SCA exemption                                      |
| Data row     | Max per MONTH — £1,000                                                                                                      |         |                                                                 | Variant is SCA exemption                                      |
| Data row     | Max per Payment — £200                                                                                                      |         |                                                                 | Variant is SCA exemption                                      |
| Data row     | Expiry Date — 24/09/2028                                                                                                    |         |                                                                 | Variant is SCA exemption                                      |
| Title        | Select payment method                                                                                                       |         |                                                                 | Variant is SCA exemption                                      |
| Data row     | Credit/Debit Card — \<                                                                                                      |         |                                                                 | Variant is SCA exemption                                      |
| Data row     | Pay by bank account                                                                                                         |         |                                                                 | Variant is SCA exemption                                      |
| Search       | List of your saved accounts                                                                                                 |         |                                                                 | Variant is SCA exemption                                      |
| Search       | Select your Bank or Building Society                                                                                        |         |                                                                 | Variant is SCA exemption                                      |
| Data row     | Destination — Your savings account ending 5678                                                                              |         |                                                                 | Variant is Sweeping access                                    |
| Data row     | Maximum per payment — GBP 15.00                                                                                             |         |                                                                 | Variant is Sweeping access                                    |
| Data row     | Cumulative limits — GBP 31.00 per calendar month and GBP 100.00 per consent-aligned year                                    |         |                                                                 | Variant is Sweeping access                                    |
| Data row     | Periodic limits — GBP 100.00 per calendar month and GBP 900.00 per calendar year                                            |         |                                                                 | Variant is Delegated SCA                                      |
| Data row     | Start and duration — From 15 October 2027 until revoked                                                                     |         |                                                                 | Variant is Sweeping access                                    |
| Data row     | Duration — Until 31 December 2027                                                                                           |         |                                                                 | Variant is Delegated SCA                                      |
| Text         | The October cap is GBP 17.00 because 17 of its 31 days are eligible, including 15 October. Later full months use GBP 31.00. |         |                                                                 | Variant is Sweeping access                                    |
| Text         | This example uses prefilled values. In a live journey you can enter or edit the consent parameters.                         |         |                                                                 | Variant is Sweeping access                                    |
| Text         | The simulator uses fixed sample values. In a live journey, you can set or edit the consent parameters.                      |         |                                                                 | Variant is Delegated SCA                                      |
| Account list | \[ASPSP] current account — ending 1234                                                                                      | 15      |                                                                 | Account selection is At PISP                                  |
| Data row     | Debit account — choose at \[ASPSP]                                                                                          | 2       |                                                                 | Account selection is At bank and Variant is SCA exemption     |
| Data row     | Debit account — Choose at \[ASPSP]                                                                                          | 2       |                                                                 | Account selection is At bank and Variant is not SCA exemption |
| Button       | Review VRP consent                                                                                                          |         | VRP Consent Setup Information with Consent Parameters & Confirm | Variant is SCA exemption                                      |
| Button       | Review sweeping consent                                                                                                     |         | VRP Consent Setup Information with Consent Parameters & Confirm | Variant is Sweeping access                                    |
| Button       | Review consent                                                                                                              |         | VRP Consent Setup Information with Consent Parameters & Confirm | Variant is Delegated SCA                                      |

## Screen: VRP Consent Setup Information with Consent Parameters & Confirm

| Setting | Value                                                           |
| ------- | --------------------------------------------------------------- |
| Party   | PISP                                                            |
| Stage   | VRP Consent Setup Information with Consent Parameters & Confirm |
| Source  | Illustrative variation                                          |

| Element          | Text                                                                                                                          | Roundel | Goes to          | Show when                                                     |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------- | ---------------- | ------------------------------------------------------------- |
| Title            | Setup Variable Recurring Payment                                                                                              | 3       |                  | Variant is SCA exemption                                      |
| Title            | Setup Variable Recurring Payment                                                                                              | 3       |                  | Variant is Delegated SCA                                      |
| Title            | Review your sweeping consent                                                                                                  | 3       |                  | Variant is Sweeping access                                    |
| Text             | We need your permission to setup a Variable Recurring Payment (VRP) with \[YOUR ASPSP] within  the payment rules below:       |         |                  | Variant is SCA exemption                                      |
| Text             | Allow \[TPP name] to initiate recurring transfers to your savings account within the agreed limits.                           | 11      |                  | Variant is Sweeping access                                    |
| Text             | Allow \[TPP name] to initiate recurring payments within these limits. You will authenticate each payment separately.          | 11      |                  | Variant is Delegated SCA                                      |
| Text             | **Payment Rules**                                                                                                             | 23      |                  | Variant is SCA exemption                                      |
| Data row         | Payment to — Example Energy                                                                                                   |         |                  | Variant is SCA exemption                                      |
| Data row         | Reference — DF134579012                                                                                                       |         |                  | Variant is SCA exemption                                      |
| Data row         | Max per MONTH — £1,000                                                                                                        |         |                  | Variant is SCA exemption                                      |
| Data row         | Max per Payment — £200                                                                                                        |         |                  | Variant is SCA exemption                                      |
| Data row         | Destination — Your savings account ending 5678                                                                                |         |                  | Variant is Sweeping access                                    |
| Data row         | Maximum per payment — GBP 15.00                                                                                               |         |                  | Variant is Sweeping access                                    |
| Data row         | Cumulative limits — GBP 17.00 for the first partial month, then GBP 31.00 per full month; GBP 100.00 per consent-aligned year |         |                  | Variant is Sweeping access                                    |
| Data row         | Periodic limits — GBP 100.00 per calendar month and GBP 900.00 per calendar year                                              |         |                  | Variant is Delegated SCA                                      |
| Data row         | Start and duration — From 15 October 2027 until revoked                                                                       |         |                  | Variant is Sweeping access                                    |
| Data row         | Duration — Until 31 December 2027                                                                                             |         |                  | Variant is Delegated SCA                                      |
| Data row         | To Account                                                                                                                    |         |                  |                                                               |
| Data row         | ASPSP2                                                                                                                        |         |                  | Variant is SCA exemption                                      |
| Data row         | Sort Code — 98-76-54                                                                                                          |         |                  | Variant is SCA exemption                                      |
| Data row         | Account Number — 13578642                                                                                                     |         |                  | Variant is SCA exemption                                      |
| Data row         | From Account                                                                                                                  |         |                  |                                                               |
| Data row         | Debit account — \[ASPSP] current account ending 1234                                                                          |         |                  | Variant is SCA exemption                                      |
| Data row         | Duration — until 24 September 2028                                                                                            |         |                  | Variant is SCA exemption                                      |
| Data row         | Debit account — choose at \[ASPSP]                                                                                            |         |                  | Account selection is At bank and Variant is SCA exemption     |
| Data row         | Debit account — Choose at \[ASPSP]                                                                                            |         |                  | Account selection is At bank and Variant is not SCA exemption |
| Link             | Terms                                                                                                                         | 12      | Sample terms     |                                                               |
| Text             | We will securely transfer you to \[YOUR ASPSP] to authenticate.                                                               | 13      |                  |                                                               |
| Secondary button | Back                                                                                                                          |         | Back             |                                                               |
| Button           | I Allow                                                                                                                       |         | Redirect to bank |                                                               |

## Screen: Sample terms

| Setting | Value |
| ------- | ----- |
| Party   | PISP |
| Stage   | VRP Consent Setup Information with Consent Parameters & Confirm |
| Source  | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Sample recurring payment terms | | | Variant is not Sweeping access |
| Title | Sample sweeping terms | | | Variant is Sweeping access |
| Text | [TPP name] can initiate payments only to the fixed payee and within the agreed limits. You can revoke this consent. These terms are part of the simulation. | | | Variant is SCA exemption |
| Text | [TPP name] can initiate transfers only to the agreed destination and within the consent limits. You can revoke consent at your bank. | | | Variant is Sweeping access |
| Text | Each payment requires separate authentication and must be within the consent limits. You can revoke consent at your bank. | | | Variant is Delegated SCA |
| Button | Return to consent | | Back | |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authentication |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | 14 | |
| Button | Continue to simulate the redirect | | Review at bank |

## Screen: Choose account

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authentication |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Choose the account to pay from | | | Variant is not Sweeping access |
| Title | Choose the account to sweep from | | | Variant is Sweeping access |
| Account list | [ASPSP] current account — ending 1234 | 2 | | |
| Button | Confirm account | | Review at bank | Variant is not Sweeping access |
| Button | Confirm debit account | | Review at bank | Variant is Sweeping access |

## Screen: Review at bank

| Setting | Value                  |
| ------- | ---------------------- |
| Party   | ASPSP                  |
| Stage   | Authentication         |
| Source  | Illustrative variation |

| Element  | Text                                                                                                                          | Roundel | Goes to              | Show when                  |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- | ------- | -------------------- | -------------------------- |
| Title    | Variable Recurring Payment                                                                                                    |         |                      | Variant is SCA exemption   |
| Title    | Review your sweeping consent                                                                                                  | 4       |                      | Variant is Sweeping access |
| Title    | Review your consent                                                                                                           | 4       |                      | Variant is Delegated SCA   |
| Text     | \[TPP NAME] needs your permission to make payment(s) from your account within the payment rules below:                        |         |                      | Variant is SCA exemption   |
| Data row | Who you're paying                                                                                                             | 4       |                      | Variant is SCA exemption   |
| Data row | Payee Name — Example Energy                                                                                                   |         |                      | Variant is SCA exemption   |
| Data row | Payee Bank — ASPSP 2                                                                                                          |         |                      | Variant is SCA exemption   |
| Data row | Sort Code — 98-76-54                                                                                                          |         |                      | Variant is SCA exemption   |
| Data row | Account Number — 13578642                                                                                                     |         |                      | Variant is SCA exemption   |
| Data row | Reference — DF134579012                                                                                                       |         |                      | Variant is SCA exemption   |
| Data row | Debit account — ending 1234                                                                                                   |         |                      | Variant is Delegated SCA   |
| Text     | Payment rules                                                                                                                 | 24      |                      | Variant is SCA exemption   |
| Data row | Max per MONTH — £1,000                                                                                                        |         |                      | Variant is SCA exemption   |
| Data row | Max per Payment — £200                                                                                                        |         |                      | Variant is SCA exemption   |
| Data row | Expiry Date — 24 September 2028                                                                                               |         |                      | Variant is SCA exemption   |
| Text     | **From account**                                                                                                              |         |                      | Variant is SCA exemption   |
| Data Row | Debit account — \[ASPSP] current account ending 1234                                                                          |         |                      | Variant is SCA exemption   |
| Data row | Debit and destination accounts — Current account ending 1234 to savings account ending 5678                                   |         |                      | Variant is Sweeping access |
| Data row | Maximum per payment — GBP 30.00                                                                                               |         |                      | Variant is Delegated SCA   |
| Data row | Maximum per payment — GBP 15.00                                                                                               |         |                      | Variant is Sweeping access |
| Data row | Cumulative limits — GBP 17.00 for the first partial month, then GBP 31.00 per full month; GBP 100.00 per consent-aligned year | 22      |                      | Variant is Sweeping access |
| Data row | Periodic limits — GBP 100.00 per calendar month and GBP 900.00 per calendar year                                              |         |                      | Variant is Delegated SCA   |
| Data row | Start and duration — From 15 October 2027 until revoked                                                                       |         |                      | Variant is Sweeping access |
| Data row | Duration — Until 31 December 2027                                                                                             |         |                      | Variant is Delegated SCA   |
| Text     | In this example, we’ll add your savings account to Trusted Beneficiaries for eligible sweeps.                                 | 17      |                      | Variant is Sweeping access |
| Text     | We will add Example Energy to your list of payees                                                                             |         |                      | Variant is SCA exemption   |
| Text     | Review these details before starting authentication.                                                                          |         |                      | Variant is Sweeping access |
| Text     | Review the details before starting authentication.                                                                            |         |                      | Variant is Delegated SCA   |
| Button   | Authenticate to setup                                                                                                         | 16      | Authenticate consent |                            |

## Screen: Authenticate consent

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authentication |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Authenticate your VRP consent | | | Variant is SCA exemption |
| Title | Authenticate your sweeping consent | | | Variant is Sweeping access |
| Title | Authenticate your consent | | | Variant is Delegated SCA |
| Biometric | Simulated strong customer authentication is required for consent setup. Do not enter real credentials. | 5 | | Variant is SCA exemption |
| Biometric | Simulated SCA is required for consent setup. Do not enter real credentials. | 5 | | Variant is Sweeping access |
| Biometric | Simulated strong customer authentication for consent setup. Do not enter real credentials. | 5 | | Variant is Delegated SCA |
| Button | Authenticate consent | | Return to provider | |

## Screen: Return to provider

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | VRP Consent Setup Successful |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 18 | |
| Button | Continue to simulate the return | | Consent confirmed |

## Screen: Consent confirmed

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | VRP Consent Setup Successful |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | VRP consent set up | 6 | | Variant is not Sweeping access |
| Title | Sweeping consent set up | 6 | | Variant is Sweeping access |
| Data row | Consent ID — DEMO-VRP-1042 | | | Variant is not Sweeping access |
| Data row | Consent ID — DEMO-SWEEP-1042 | | | Variant is Sweeping access |
| Text | The bank confirmed the consent. No payment has been initiated yet. | | | Variant is SCA exemption |
| Text | Setup alone does not initiate a payment. The next screen simulates a separate, later attempt. | | | Variant is Sweeping access |
| Text | The bank confirmed setup. No payment has been initiated. You must be in session to authenticate a later payment. | | | Variant is Delegated SCA |
| Button | Simulate a later payment | | Later payment | Variant is not Sweeping access |
| Button | View later sweep | | Later payment | Variant is Sweeping access |

## Screen: Later payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Attempt payment |
| Source | Illustrative variation |

| Element  | Text                                                                                                                                                         | Roundel | Goes to           | Show when                                                                             |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- | ----------------- | ------------------------------------------------------------------------------------- |
| Title    | Simulate the PISP’s later payment attempt                                                                                                                    | 7       |                   | Variant is SCA exemption                                                              |
| Title    | Simulate a sweep during October                                                                                                                              |         |                   | Variant is Sweeping access                                                            |
| Data row | Fixed payee — Example Energy                                                                                                                                 |         |                   | Variant is SCA exemption                                                              |
| Data row | Destination — Your savings account ending 5678                                                                                                               |         |                   | Variant is Sweeping access                                                            |
| Data row | Amount — GBP 25.00                                                                                                                                           |         |                   | Variant is SCA exemption and Scenario is Eligible payment or Bank requires SCA        |
| Data row | Amount — GBP 210.00                                                                                                                                          |         |                   | Variant is SCA exemption and Scenario is Above per-payment limit                      |
| Data row | Amount — GBP 25.00; already paid this calendar month: GBP 985.00                                                                                             |         |                   | Variant is SCA exemption and Scenario is Above cumulative limit                       |
| Data row | Amount — GBP 25.00; consent revoked since setup                                                                                                              |         |                   | Variant is SCA exemption and Scenario is Consent revoked                              |
| Data row | Amount — GBP 8.00                                                                                                                                            |         |                   | Variant is Sweeping access and Scenario is Within prorated limit or Bank requires SCA |
| Data row | Amount — GBP 14.00                                                                                                                                           |         |                   | Variant is Sweeping access and Scenario is Above prorated limit                       |
| Data row | Amount — GBP 8.00; consent revoked at the bank                                                                                                               |         |                   | Variant is Sweeping access and Scenario is Consent revoked                            |
| Data row | Already swept this calendar month — GBP 5.00 of GBP 17.00                                                                                                    |         |                   | Variant is Sweeping access                                                            |
| Text     | The PISP can request a funds check before payment. This example does not perform one; availability never overrides consent limits or guarantees execution.   | 19      |                   | Variant is SCA exemption                                                              |
| Text     | The PISP can request confirmation of funds before initiating a sweep. The simulator does not make this request. A Yes would not override the consent limits. | 19      |                   | Variant is Sweeping access                                                            |
| Button   | Simulate later attempt                                                                                                                                       |         | Payment initiated | Variant is SCA exemption                                                              |
| Button   | Simulate sweep                                                                                                                                               |         | Payment initiated | Variant is Sweeping access                                                            |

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
| Data row | Sample sort code and account number — 00-00-00 / 00000000 (demo only) | | |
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
| Data row | Payee account — 00-00-00 / 00000000 (demo only) | | | |
| Data row | Debit account — ending 1234 | | | |
| Data row | Amount — GBP 40.00 | | | Scenario is Above per-payment limit |
| Data row | Amount — GBP 24.00 | | | Scenario is not Above per-payment limit |
| Data row | Reference — INV-1042 | | | |
| Text | Delegated SCA binds approval to the specific amount and payee. No real credentials are used. | | | |
| Text | The PISP can request Confirmation of Funds before submission. This example does not make a funds check. | 19 | | |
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
| Title | Payment initiated | 10 | | Variant is not Sweeping access |
| Title | Sweep initiated | 10 | | Variant is Sweeping access |
| Data row | Payment — GBP 25.00 to Example Energy | | | Variant is SCA exemption |
| Data row | Payment — GBP 8.00 to savings account ending 5678 via Faster Payments | | | Variant is Sweeping access |
| Data row | Payment — GBP 24.00 to Example Supplies via Faster Payments | | | Variant is Delegated SCA |
| Data row | Payment ID — DEMO-PAY-1042 | | | |
| Data row | Authentication — Bank applied an available exemption; no new customer authentication | 8 | | Variant is SCA exemption |
| Data row | Authentication — Bank applied the Trusted Beneficiary exemption | 8 | | Variant is Sweeping access |
| Data row | Execution status — Not confirmed | | | Variant is not Delegated SCA |
| Data row | Execution and settlement — Not confirmed | | | Variant is Delegated SCA |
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
| Title | Payment not initiated | 10 | | Variant is not Sweeping access |
| Title | Sweep not initiated | 10 | | Variant is Sweeping access |
| Text | The bank rejected GBP 210.00 because the maximum per payment is GBP 200.00. | 7 | | Variant is SCA exemption and Scenario is Above per-payment limit |
| Text | The bank rejected GBP 40.00 because the consent caps each payment at GBP 30.00. | 7 | | Variant is Delegated SCA and Scenario is Above per-payment limit |
| Text | The bank rejected GBP 25.00 because it would take the calendar-month total to GBP 1,010.00, above the GBP 1,000.00 limit. | 7 | | Scenario is Above cumulative limit |
| Text | This payment would take the October total to GBP 19.00, above the first-period limit of GBP 17.00. | 7 | | Scenario is Above prorated limit |
| Text | The bank rejected the payment because the consent was revoked before the attempt. | 7 | | Variant is SCA exemption and Scenario is Consent revoked |
| Text | The bank rejected the sweep because the consent was revoked. | 7 | | Variant is Sweeping access and Scenario is Consent revoked |
| Text | The bank rejected the payment because the consent was revoked before this attempt. | 7 | | Variant is Delegated SCA and Scenario is Consent revoked |
| Button | Start again | | Restart | |

## Screen: Additional authentication required

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show result |
| Source | Illustrative variation |
| Outcome | Failed |
| Outcome summary | The bank required authentication. No payment was initiated. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Payment not initiated: bank requires authentication | 10 | | Variant is SCA exemption |
| Title | Sweep not initiated: bank requires authentication | 10 | | Variant is Sweeping access |
| Text | The bank exceptionally requires SCA for this payment. The unattended attempt cannot complete the required authentication. | 8 | | Variant is SCA exemption |
| Text | The bank exceptionally requires SCA for this sweep. No authentication was completed in this unattended attempt. | 8 | | Variant is Sweeping access |
| Button | Start again | | Restart | |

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
| Text | Authentication was not completed for this amount and payee. No instruction was sent to the bank. | 9 | |
| Button | Start again | | Restart |