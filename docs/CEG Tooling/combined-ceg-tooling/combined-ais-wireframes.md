---
title: 'Wireframes: Combined AIS'
excerpt: >-
  Configure one AIS simulator with conditional options for consent and corporate
  access.
hidden: true
---
Use these screen definitions to run both AIS variants in one simulator. The screens use sample data and do not authenticate anyone or share account information.

## Journey

| Setting       | Value                   |
| ------------- | ----------------------- |
| Journey name  | Combined AIS            |
| Service       | AIS                     |
| Guidance page | combined-ais            |
| Start screen  | Select account provider |
| TPP role      | AISP                    |
| TPP name      | Lumen Business          |
| Agent name    | Witchell Shott Ltd.     |
| ASPSP name    | Global Bank             |
| Start date    | 19/04/2026              |
| Expiry date   | 20/04/2027              |

## Stages

| Stage                         | Party |
| ----------------------------- | ----- |
| Select ASPSP                  | AISP  |
| Review Data Request & Consent | AISP  |
| Authentication                | ASPSP |
| Select Accounts & Proceed     | ASPSP |
| Data Request Confirmation     | AISP  |

## Options

| Option | Choice | Default | Available when | Description |
| --- | --- | --- | --- | --- |
| Variant | Account Information Consent | Yes | | Set up account information access. |
| Variant | Corporate AIS access | | | Request access to accounts you have authority to share. |
| Agent | No agent | Yes | | The AISP acts directly. |
| Agent | Agent acting for the AISP | | | The agent acts on the AISP's behalf. |
| Authentication | Simulated bank authentication | Yes | Variant is Account Information Consent | Simulate the bank's authentication step. |
| Authentication | Biometric in banking app | | Variant is Corporate AIS access and Device is Mobile app | Simulate authentication in the banking app. |
| Authentication | Scan a QR code with banking app | | Variant is Corporate AIS access and Device is Desktop browser | Simulate scanning the browser's code with the banking app. |
| Authentication | Password and one-time passcode | | Variant is Corporate AIS access | Simulate browser authentication without entering credentials. |
| Scenario | Access granted | Yes | Variant is Account Information Consent | The AISP receives the requested data. |
| Scenario | Access granted (published wireframe) | | Variant is Corporate AIS access | Follow the successful corporate outcome. |
| Scenario | Request received – awaiting corporate authorisation | | Variant is Corporate AIS access | Further organisational approval is required. |
| Scenario | Authentication fails | | | The bank cannot authenticate the customer. |
| Scenario | No eligible accounts | | Variant is Corporate AIS access | The customer has no accounts they can share. |
| Scenario | Request rejected by organisation policy | | Variant is Corporate AIS access | The organisation does not allow sharing with the AISP. |
| Scenario | ASPSP unavailable | | Variant is Corporate AIS access | Redirection to the bank fails. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Redirect to bank | Continue | Scenario is ASPSP unavailable | Account provider unavailable |
| Authenticate at bank | | Scenario is Authentication fails | Authentication failed |
| Authenticate at bank | | Scenario is No eligible accounts | No eligible accounts |
| Select accounts | Confirm | Scenario is Request rejected by organisation policy | Organisation rejects request |
| Return to AISP | Continue | Scenario is Request received – awaiting corporate authorisation | Request received |

## Screen: Select account provider

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Select ASPSP |
| Source | Illustrative variation |
| Back allowed | No |

| Element   | Text                                                                                                                    | Roundel | Goes to        | Show when                                                     |
| --------- | ----------------------------------------------------------------------------------------------------------------------- | ------- | -------------- | ------------------------------------------------------------- |
| Progress  | Consent (current); Authenticate; Complete                                                                               |         |                | Variant is Corporate AIS access                               |
| Title     | Select the account provider you are giving access to                                                                    |         |                | Variant is Account Information Consent                        |
| Title     | Select the account provider you are giving access to                                                                    |         |                | Variant is Corporate AIS access                               |
| Text      | If we support your account provider, we will transfer you securely to your banking app to authenticate this connection. |         |                | Variant is Account Information Consent                        |
| Text      | If we support your account provider, we will transfer you securely to your banking app to authenticate this connection. |         |                | Variant is Corporate AIS access and Device is Mobile app      |
| Text      | If we support your account provider, we will transfer you securely to their website to authenticate this connection.    |         |                | Variant is Corporate AIS access and Device is Desktop browser |
| Search    | Search for your account provider                                                                                        |         |                | Variant is Account Information Consent                        |
| Search    | Enter account provider...                                                                                               | 9       |                | Variant is Corporate AIS access                               |
| Bank list | Global Bank; Safe Bank; Right Bank                                                                                      | 1       |                | Variant is Account Information Consent                        |
| Bank list | Global Bank; Safe Bank; Right Bank; Diamond Bank                                                                        |         |                | Variant is Corporate AIS access                               |
| Button    | Continue                                                                                                                |         | Review request |                                                               |

## Screen: Review request

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Review Data Request & Consent |
| Source | Illustrative variation |

| Element           | Text                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Roundel | Goes to           | Show when                                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------- | ----------------------------------------------------------------------------- |
| Progress          | Consent (current); Authenticate; Complete                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |         |                   | Variant is Corporate AIS access                                               |
| Title             | Connect your account(s)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |         |                   | Variant is Account Information Consent                                        |
| Title             | Permission to request access                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |         |                   | Variant is Corporate AIS access                                               |
| Text              | For you to use this service, \[TPP name] need to access information from your accounts at \[your ASPSP].                                                                                                                                                                                                                                                                                                                                                                                                                                            | 2       |                   | Variant is Account Information Consent and Agent is No agent                  |
| Text              | \[Agent name] acts on behalf of \[TPP name]. We use your balances and transactions to show your cash flow. No other parties will have access in this example.                                                                                                                                                                                                                                                                                                                                                                                       | 2       |                   | Variant is Account Information Consent and Agent is Agent acting for the AISP |
| Text              | For you to use this service, \[TPP name] needs to access information from your account provider.                                                                                                                                                                                                                                                                                                                                                                                                                                                    |         |                   | Variant is Corporate AIS access and Agent is No agent                         |
| Text              | For you to use this service, \[Agent name], acting on behalf of \[TPP name], needs to access information from your account provider.                                                                                                                                                                                                                                                                                                                                                                                                                |         |                   | Variant is Corporate AIS access and Agent is Agent acting for the AISP        |
| Disclosure        | Why we need you to share your data — We use your account information to show your business balances and cash flow in one place.                                                                                                                                                                                                                                                                                                                                                                                                                     |         |                   | Variant is Account Information Consent                                        |
| Disclosure        | What you'll get in return — A daily view of your business accounts and cash-flow forecasts.                                                                                                                                                                                                                                                                                                                                                                                                                                                         |         |                   | Variant is Account Information Consent                                        |
| Heading           | What we need you to share                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 3       |                   | Variant is Account Information Consent                                        |
| Data cluster list | Your Account Details — Account name and currency; Your Account Transactions — Transaction dates, amounts and references                                                                                                                                                                                                                                                                                                                                                                                                                             |         |                   | Variant is Account Information Consent                                        |
| Disclosure list   | Your Account Details — Any other name by which you refer to this account, currency of the account, account name, number and sort code; Your Regular Payments — Direct debits, standing orders, payees and scheduled payments; Your Account Transactions — Incoming and outgoing transactions, amounts, dates and references; Your Statements — Details from your statements; Your Account Features and Benefits — Product details, fees, charges and interest; Contact and Party Details — The name of the account holder and their contact details |         |                   | Variant is Account Information Consent                                        |
| Disclosure        | Why we need you to share your data — We use your account information to show your business balances and cash flow in one place.                                                                                                                                                                                                                                                                                                                                                                                                                     |         |                   | Variant is Corporate AIS access                                               |
| Disclosure        | What you'll get in return — A daily view of your business accounts and cash-flow forecasts.                                                                                                                                                                                                                                                                                                                                                                                                                                                         |         |                   | Variant is Corporate AIS access                                               |
| Heading           | What we need you to share                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 2       |                   | Variant is Corporate AIS access                                               |
| Data cluster list | Your Account Details — Account name and currency; Your Account Transactions — Transaction dates, amounts and references                                                                                                                                                                                                                                                                                                                                                                                                                             |         |                   | Variant is Corporate AIS access                                               |
| Disclosure list   | Your Account Details — Any other name by which you refer to this account, currency of the account, account name, number and sort code; Your Regular Payments — Direct debits, standing orders, payees and scheduled payments; Your Account Transactions — Incoming and outgoing transactions, amounts, dates and references; Your Statements — Details from your statements; Your Account Features and Benefits — Product details, fees, charges and interest; Contact and Party Details — The name of the account holder and their contact details |         |                   | Variant is Corporate AIS access                                               |
| Text              | This request covers the last 90 days of transactions. In this example, your consent expires 12 months after you grant it.                                                                                                                                                                                                                                                                                                                                                                                                                           |         |                   | Variant is Account Information Consent                                        |
| Info              | If you keep using this service, reconfirm your consent with us every 90 days — You don’t need to log in to your bank routinely to reconfirm. Your bank may still ask you to authenticate in permitted circumstances.                                                                                                                                                                                                                                                                                                                                | 4       |                   | Variant is Account Information Consent                                        |
| Info              | You are sharing your data from \[Start date]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |         |                   | Variant is Corporate AIS access                                               |
| Info              | We will access your data until \[Expiry date] — You will need to reconfirm your consent with us every 90 days. We will remind you when you need to do this.                                                                                                                                                                                                                                                                                                                                                                                         | 4       |                   | Variant is Corporate AIS access                                               |
| Text              | Continue to \[ASPSP] to share your account information under these terms?                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |         |                   | Variant is Corporate AIS access                                               |
| Secondary button  | Cancel                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |         | Request cancelled | Variant is Account Information Consent                                        |
| Button            | Give consent and continue                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |         | Redirect to bank  | Variant is Account Information Consent                                        |
| Button            | Continue                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |         | Redirect to bank  | Variant is Corporate AIS access                                               |
| Link              | Cancel and return to \[TPP name]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |         | Request cancelled | Variant is Corporate AIS access                                               |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authentication |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Spinner | | | | Variant is Corporate AIS access |
| Title | Taking you to [ASPSP] | | | |
| Text | You’ll authenticate with [ASPSP] to access your accounts. | 5 | | Variant is Account Information Consent |
| Text | [TPP name] is securely transferring you to [ASPSP] so you can log in and choose the accounts to share. | 5 | | Variant is Corporate AIS access |
| Small print | Simulated redirection. No real data is sent. | | | Variant is Corporate AIS access |
| Button | Continue | | Authenticate at bank | |

## Screen: Authenticate at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authentication |
| Source | Illustrative variation |
| Back allowed | No |

| Element          | Text                                                                                                                      | Roundel | Goes to           | Show when                                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------- | ----------------------------------------------------------------------------- |
| Logo             | \[ASPSP]                                                                                                                  |         |                   | Variant is Corporate AIS access                                               |
| Lock             |                                                                                                                           |         |                   | Variant is Corporate AIS access                                               |
| Title            | Authenticate with \[ASPSP]                                                                                                |         |                   | Variant is Account Information Consent                                        |
| Title            | Log in to \[ASPSP]                                                                                                        |         |                   | Variant is Corporate AIS access                                               |
| Text             | \[TPP name] requested access to your account information.                                                                 | 10      |                   | Variant is Account Information Consent and Agent is No agent                  |
| Text             | \[Agent name] requested access on behalf of \[TPP name].                                                                  | 10      |                   | Variant is Account Information Consent and Agent is Agent acting for the AISP |
| Text             | \[TPP name] has asked to access your account information.                                                                 | 10      |                   | Variant is Corporate AIS access and Agent is No agent                         |
| Text             | \[Agent name], acting on behalf of \[TPP name], has asked to access your account information.                             | 10      |                   | Variant is Corporate AIS access and Agent is Agent acting for the AISP        |
| Small print      | Authentication is simulated. Don’t enter real credentials.                                                                |         |                   | Variant is Account Information Consent                                        |
| Small print      | This is a simulation. Do not enter real credentials or scan the illustrative code.                                        |         |                   | Variant is Corporate AIS access                                               |
| Biometric        | Simulate using Face ID or your fingerprint to log in.                                                                     |         |                   | Authentication is Biometric in banking app                                    |
| QR code          | In the original journey, you scan the code with the \[ASPSP] app on your phone. Do not scan this sample code.             |         |                   | Authentication is Scan a QR code with banking app                             |
| Text             | In a live browser journey, \[ASPSP] asks for your customer ID, password and a one-time passcode. No input is needed here. |         |                   | Authentication is Password and one-time passcode                              |
| Secondary button | Cancel                                                                                                                    |         | Request cancelled |                                                                               |
| Button           | Continue                                                                                                                  |         | Select accounts   | Authentication is Simulated bank authentication                               |
| Button           | Simulate biometric approval                                                                                               |         | Select accounts   | Authentication is Biometric in banking app                                    |
| Button           | Simulate scanning the code                                                                                                |         | Select accounts   | Authentication is Scan a QR code with banking app                             |
| Button           | Simulate browser authentication                                                                                           |         | Select accounts   | Authentication is Password and one-time passcode                              |

## Screen: Select accounts

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Select Accounts & Proceed |
| Source | Illustrative variation |
| Back allowed | No |

| Element          | Text                                                                                                                                                                                                | Roundel | Goes to           | Show when                                                              |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------- | ---------------------------------------------------------------------- |
| Title            | Select account(s) to share information with \[TPP name]                                                                                                                                             | 6       |                   | Variant is Account Information Consent                                 |
| Title            | Select and confirm account(s) to share information with \[TPP name].                                                                                                                                | 6       |                   | Variant is Corporate AIS access and Agent is No agent                  |
| Title            | Select and confirm account(s) to share information with \[Agent name] acting on behalf of \[TPP name].                                                                                              | 6       |                   | Variant is Corporate AIS access and Agent is Agent acting for the AISP |
| Account list     | Current account; Savings account                                                                                                                                                                    |         |                   | Variant is Account Information Consent                                 |
| Checkboxes       | Current Account — 48-59-60 72346879 (checked); Savings Account — 10-59-60 78901234; Credit Card Account — 3456 8126 2193 8271                                                                       |         |                   | Variant is Corporate AIS access                                        |
| Disclosure       | Review the information you’ll share — Your Account Details and Your Account Transactions                                                                                                            | 11      |                   | Variant is Account Information Consent                                 |
| Disclosure       | Review the information you will be sharing — Your Account Details, Your Regular Payments, Your Account Transactions, Your Statements, Your Account Features and Benefits, Contact and Party Details |         |                   | Variant is Corporate AIS access                                        |
| Text             | \[TPP name] will get information from your account(s) until: **\[Expiry date]**                                                                                                                     |         |                   | Variant is Account Information Consent                                 |
| Text             | \[TPP name] will get information from your account(s) until: **\[Expiry date]**                                                                                                                     |         |                   | Variant is Corporate AIS access                                        |
| Secondary button | Cancel                                                                                                                                                                                              |         | Request cancelled |                                                                        |
| Button           | Confirm                                                                                                                                                                                             | 14      | Return to AISP    |                                                                        |

## Screen: Return to AISP

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Data Request Confirmation |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Accounts selected | | | Variant is Account Information Consent |
| Text | Your request was successful. We’ll automatically take you back to [TPP name]. | 12 | | Variant is Account Information Consent |
| Small print | Select Continue to simulate the automatic return. | | | Variant is Account Information Consent |
| Spinner | | | | Variant is Corporate AIS access |
| Title | Taking you back to [TPP name] | | | Variant is Corporate AIS access |
| Text | You have finished at [ASPSP]. | | | Variant is Corporate AIS access |
| Button | Continue | | Access granted | |

## Screen: Access granted

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Data Request Confirmation |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The AISP received the requested information from the selected accounts. |

| Element          | Text                                                                      | Roundel | Goes to | Show when                              |
| ---------------- | ------------------------------------------------------------------------- | ------- | ------- | -------------------------------------- |
| Progress         | Consent (done); Authenticate (done); Complete (current)                   |         |         | Variant is Corporate AIS access        |
| Title            | Thank you                                                                 | 7       |         | Variant is Account Information Consent |
| Title            | Thank you                                                                 | 13      |         | Variant is Corporate AIS access        |
| Success icon     |                                                                           |         |         | Variant is Account Information Consent |
| Success icon     |                                                                           |         |         | Variant is Corporate AIS access        |
| Text             | We have received the requested information from your selected account(s). |         |         | Variant is Account Information Consent |
| Text             | We have received the requested information from your selected account(s). |         |         | Variant is Corporate AIS access        |
| Logo             | \[ASPSP]                                                                  |         |         | Variant is Account Information Consent |
| Logo             | \[ASPSP]                                                                  |         |         | Variant is Corporate AIS access        |
| Disclosure       | View the data — Balances and transactions from your selected account(s).  |         |         | Variant is Account Information Consent |
| Disclosure       | View the data — Balances and transactions from your selected account(s).  |         |         | Variant is Corporate AIS access        |
| Small print      | We will access your information from your accounts until \[Expiry date].  |         |         | Variant is Account Information Consent |
| Small print      | We will access your information from your accounts until \[Expiry date].  |         |         | Variant is Corporate AIS access        |
| Secondary button | View Dashboard                                                            |         |         |                                        |
| Button           | View new plan                                                             |         |         |                                        |
| Button           | Start again                                                               |         | Restart |                                        |

## Screen: Request received

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Data Request Confirmation |
| Source | Illustrative variation |
| Outcome | Partial |
| Outcome summary | The request is awaiting further corporate authorisation. No account information has been shared. |

| Element      | Text                                                                                                                                   | Roundel | Goes to | Show when                       |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------- | ------- | ------- | ------------------------------- |
| Progress     | Consent (done); Authenticate (done); Complete (current)                                                                                |         |         |                                 |
| Title        | Request received                                                                                                                       | 8       |         | Variant is Corporate AIS access |
| Pending icon |                                                                                                                                        |         |         |                                 |
| Text         | \[ASPSP] has received your request to share account information with \[TPP name].                                                      |         |         |                                 |
| Notice       | Your organisation needs to authorise this request before we can access your account information. We'll let you know when this is done. |         |         |                                 |
| Logo         | \[ASPSP]                                                                                                                               |         |         |                                 |
| Button       | Start again                                                                                                                            |         | Restart |                                 |

## Screen: Authentication failed

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authentication |
| Source | Illustrative variation |
| Outcome | Failed |
| Outcome summary | The bank could not authenticate you. No data was shared. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Error icon | | | | Variant is Corporate AIS access |
| Title | We couldn’t authenticate you | | | Variant is Account Information Consent |
| Title | We couldn't log you in | | | Variant is Corporate AIS access |
| Text | We could not confirm your identity, so the request from [TPP name] has not been completed. | | | Variant is Corporate AIS access |
| Button | Start again | | Restart | |

## Screen: No eligible accounts

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Select Accounts & Proceed |
| Source | Illustrative variation |
| Outcome | Consent issue |
| Outcome summary | You have no business accounts you are authorised to share. No data was shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Error icon | | | |
| Title | No accounts available to share | | |
| Text | You don't have authority to share information from any [ASPSP] business accounts. Ask an administrator in your organisation to give you access. | | |
| Button | Start again | | Restart |

## Screen: Organisation rejects request

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Select Accounts & Proceed |
| Source | Illustrative variation |
| Outcome | Rejected |
| Outcome summary | Organisation policy blocks this request. No data was shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Error icon | | | |
| Title | Your organisation does not allow this request | | |
| Text | Your organisation's settings at [ASPSP] do not allow account information to be shared with [TPP name]. | | |
| Button | Start again | | Restart |

## Screen: Account provider unavailable

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Authentication |
| Source | Illustrative variation |
| Outcome | Error |
| Outcome summary | The AISP could not reach the account provider. No data was shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Error icon | | | |
| Title | [ASPSP] is not available right now | | |
| Text | We couldn't connect to [ASPSP]. Nothing has been shared. Please try again later. | | |
| Button | Try again | | Restart |

## Screen: Request cancelled

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Data Request Confirmation |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | You cancelled the request. No data was shared. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Request cancelled | | | |
| Text | No account information was shared. | | | Variant is Account Information Consent |
| Text | You cancelled the request. No account information has been shared with [TPP name]. | | | Variant is Corporate AIS access |
| Button | Start again | | Restart | |