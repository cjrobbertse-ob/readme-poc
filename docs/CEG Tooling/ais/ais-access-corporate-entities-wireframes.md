---
title: 'Wireframes: AIS Access for PSUs from Corporate Entities'
deprecated: false
hidden: true
link:
  new_tab: false
metadata:
  robots: index
---
This page drives the interactive journey. Readers never see it directly. Edit the tables below and publish; the interactive journey picks up the change the next time it is opened. See the author guide for every element type and setting.

## Journey

| Setting       | Value                                       |
| ------------- | ------------------------------------------- |
| Journey name  | AIS Access for PSUs from Corporate Entities |
| Service       | AIS                                         |
| Guidance page | ais-access-corporate-entities               |
| Start screen  | Select account provider                     |
| TPP role      | AISP                                        |
| TPP name      | Lumen Business                              |
| Agent name    | Northgate Advisory                          |
| ASPSP name    | Global Bank                                 |
| Start date    | 19/04/2026                                  |
| Expiry date   | 20/04/2027                                  |

## Stages

| Stage                                       | Party |
| ------------------------------------------- | ----- |
| Select ASPSP                                | AISP  |
| Review data request & consent               | AISP  |
| Authentication                              | ASPSP |
| Select accounts & request authorisation     | ASPSP |
| Request received by ASPSP for authorisation | AISP  |

## Options

| Option         | Choice                                              | Default | Available when            | Description                                                                                               |
| -------------- | --------------------------------------------------- | ------- | ------------------------- | --------------------------------------------------------------------------------------------------------- |
| Scenario       | Access granted (published wireframe)                | Yes     |                           | The journey exactly as shown in the published CEG wireframes.                                             |
| Scenario       | Request received – awaiting corporate authorisation |         |                           | The ASPSP has received the request, but it is subject to further internal authorisation by the corporate. |
| Scenario       | Authentication fails                                |         |                           | The ASPSP cannot authenticate the PSU.                                                                    |
| Scenario       | No eligible accounts                                |         |                           | The PSU does not have delegated authority over any account they could share.                              |
| Scenario       | Request rejected by organisation policy             |         |                           | The corporate's settings at the ASPSP do not allow sharing with this AISP.                                |
| Scenario       | ASPSP unavailable                                   |         |                           | A technical error stops the redirection to the ASPSP.                                                     |
| Authentication | Biometric in banking app                            | Yes     | Device is Mobile app      | App-based redirection: the PSU authenticates in their banking app.                                        |
| Authentication | Scan a QR code with banking app                     |         | Device is Desktop browser | The PSU scans a code on screen with their banking app.                                                    |
| Authentication | Password and one-time passcode                      |         |                           | Browser-based redirection to the ASPSP's website.                                                         |
| Agent          | No agent                                            | Yes     |                           | The AISP deals with the PSU directly.                                                                     |
| Agent          | Agent acting on behalf of the AISP                  |         |                           | An agent is the customer-facing entity.                                                                   |

## Routes

| From screen                     | Control               | When                                                | Go to                               |
| ------------------------------- | --------------------- | --------------------------------------------------- | ----------------------------------- |
| Redirecting to account provider | Continue              | Scenario is ASPSP unavailable                       | Account provider unavailable        |
| Log in to account provider      | Log in                | Scenario is Authentication fails                    | Authentication failed               |
| Log in to account provider      | I've scanned the code | Scenario is Authentication fails                    | Authentication failed               |
| Log in to account provider      | Log in                | Scenario is No eligible accounts                    | No eligible accounts                |
| Log in to account provider      | I've scanned the code | Scenario is No eligible accounts                    | No eligible accounts                |
| Select accounts                 | Confirm               | Scenario is Request rejected by organisation policy | Organisation does not allow sharing |
| Returning to AISP               | Continue              | Scenario is Request received                        | Request received                    |

## Screen: Select account provider

| Setting      | Value               |
| ------------ | ------------------- |
| Party        | AISP                |
| Stage        | Select ASPSP        |
| Source       | Published wireframe |
| Back allowed | No                  |

| Element   | Text                                                                                                                    | Roundel | Goes to                      | Show when                 |
| --------- | ----------------------------------------------------------------------------------------------------------------------- | ------- | ---------------------------- | ------------------------- |
| Progress  | Consent (current); Authenticate; Complete                                                                               |         |                              |                           |
| Title     | Select the account provider you are giving access to                                                                    |         |                              |                           |
| Text      | If we support your account provider, we will transfer you securely to your banking app to authenticate this connection. |         |                              | Device is Mobile app      |
| Text      | If we support your account provider, we will transfer you securely to their website to authenticate this connection.    |         |                              | Device is Desktop browser |
| Search    | Enter account provider...                                                                                               | 1       |                              |                           |
| Bank list | Global Bank; Safe Bank; Right Bank; Diamond Bank                                                                        |         |                              |                           |
| Button    | Continue                                                                                                                |         | Permission to request access |                           |

## Screen: Permission to request access

| Setting | Value                         |
| ------- | ----------------------------- |
| Party   | AISP                          |
| Stage   | Review data request & consent |
| Source  | Published wireframe           |

| Element          | Text                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Roundel | Goes to                         | Show when                                   |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ------------------------------- | ------------------------------------------- |
| Progress         | Consent (current); Authenticate; Complete                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |         |                                 |                                             |
| Title            | Permission to request access                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |         |                                 |                                             |
| Text             | For you to use this service, \[TPP name] need to access information from your account provider.                                                                                                                                                                                                                                                                                                                                                                                                                                                     |         |                                 | Agent is No agent                           |
| Text             | For you to use this service, \[Agent name], acting on behalf of \[TPP name], need to access information from your account provider.                                                                                                                                                                                                                                                                                                                                                                                                                 |         |                                 | Agent is Agent acting on behalf of the AISP |
| Disclosure       | Why we need you to share your data — We use your account information to show your business balances and cash flow in one place.                                                                                                                                                                                                                                                                                                                                                                                                                     |         |                                 |                                             |
| Disclosure       | What you'll get in return — A daily view of your business accounts and cash-flow forecasts.                                                                                                                                                                                                                                                                                                                                                                                                                                                         |         |                                 |                                             |
| Heading          | What we need you to share                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 2       |                                 |                                             |
| Disclosure list  | Your Account Details — Any other name by which you refer to this account, currency of the account, account name, number and sort code; Your Regular Payments — Direct debits, standing orders, payees and scheduled payments; Your Account Transactions — Incoming and outgoing transactions, amounts, dates and references; Your Statements — Details from your statements; Your Account Features and Benefits — Product details, fees, charges and interest; Contact and Party Details — The name of the account holder and their contact details | 3       |                                 |                                             |
| Info             | You are sharing your data from \[Start date]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |         |                                 |                                             |
| Info             | We will access your data until \[Expiry date] — From 26 March 2022, the rules for access to account information changed. You won't need to regularly re-authenticate with your bank to continue to use our service, except in certain circumstances when they may need additional reassurance to check that it is you. You will instead need to reconfirm your consent with us every 90 days. We will remind you when you need to do this.                                                                                                          | 4       |                                 |                                             |
| Text             | Continue to \[ASPSP] to share your account information under these terms?                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |         |                                 |                                             |
| Secondary button | Back                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |         | Back                            |                                             |
| Button           | Continue                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |         | Redirecting to account provider |                                             |
| Link             | Cancel and return to \[TPP name]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |         | Request cancelled               |                                             |

## Screen: Redirecting to account provider

| Setting      | Value                  |
| ------------ | ---------------------- |
| Party        | Redirect               |
| Stage        | Authentication         |
| Source       | Illustrative variation |
| Back allowed | No                     |

| Element     | Text                                                                                                     | Roundel | Goes to                    | Show when |
| ----------- | -------------------------------------------------------------------------------------------------------- | ------- | -------------------------- | --------- |
| Spinner     |                                                                                                          |         |                            |           |
| Title       | Taking you to \[ASPSP]                                                                                   |         |                            |           |
| Text        | \[TPP name] is securely transferring you to \[ASPSP] so you can log in and choose the accounts to share. |         |                            |           |
| Small print | Simulated redirection. No real data is sent.                                                             |         |                            |           |
| Button      | Continue                                                                                                 |         | Log in to account provider |           |

## Screen: Log in to account provider

| Setting      | Value                  |
| ------------ | ---------------------- |
| Party        | ASPSP                  |
| Stage        | Authentication         |
| Source       | Illustrative variation |
| Back allowed | No                     |

| Element          | Text                                                                                          | Roundel | Goes to           | Show when                                        |
| ---------------- | --------------------------------------------------------------------------------------------- | ------- | ----------------- | ------------------------------------------------ |
| Logo             | \[ASPSP]                                                                                      |         |                   |                                                  |
| Lock             |                                                                                               |         |                   |                                                  |
| Title            | Log in to \[ASPSP]                                                                            |         |                   |                                                  |
| Text             | \[TPP name] has asked to access your account information.                                     |         |                   | Agent is No agent                                |
| Text             | \[Agent name], acting on behalf of \[TPP name], has asked to access your account information. |         |                   | Agent is Agent acting on behalf of the AISP      |
| Biometric        | Use Face ID or your fingerprint to log in                                                     |         |                   | Authentication is Biometric                      |
| QR code          | Scan this code with the \[ASPSP] app on your phone                                            |         |                   | Authentication is Scan a QR code                 |
| Field            | Customer ID — Enter your customer ID                                                          |         |                   | Authentication is Password and one-time passcode |
| Password field   | Password — Enter your password                                                                |         |                   | Authentication is Password and one-time passcode |
| Passcode field   | One-time passcode — 6-digit code sent to your phone                                           |         |                   | Authentication is Password and one-time passcode |
| Secondary button | Cancel                                                                                        |         | Request cancelled |                                                  |
| Button           | Log in with Face ID                                                                           |         | Select accounts   | Authentication is Biometric                      |
| Button           | I've scanned the code                                                                         |         | Select accounts   | Authentication is Scan a QR code                 |
| Button           | Log in                                                                                        |         | Select accounts   | Authentication is Password and one-time passcode |

## Screen: Authentication failed

| Setting      | Value                  |
| ------------ | ---------------------- |
| Party        | ASPSP                  |
| Stage        | Authentication         |
| Source       | Illustrative variation |
| Back allowed | No                     |

| Element    | Text                                                                                        | Roundel | Goes to                   | Show when |
| ---------- | ------------------------------------------------------------------------------------------- | ------- | ------------------------- | --------- |
| Error icon |                                                                                             |         |                           |           |
| Title      | We couldn't log you in                                                                      |         |                           |           |
| Text       | We could not confirm your identity, so the request from \[TPP name] has not been completed. |         |                           |           |
| Button     | Return to \[TPP name]                                                                       |         | Could not connect account |           |

## Screen: Select accounts

| Setting      | Value                                   |
| ------------ | --------------------------------------- |
| Party        | ASPSP                                   |
| Stage        | Select accounts & request authorisation |
| Source       | Published wireframe                     |
| Back allowed | No                                      |

| Element          | Text                                                                                                                                                                                                | Roundel | Goes to           | Show when                                   |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------- | ------------------------------------------- |
| Title            | Select and confirm account(s) to share information with \[TPP name].                                                                                                                                | 5       |                   | Agent is No agent                           |
| Title            | Select and confirm account(s) to share information with \[Agent name] acting on behalf of \[TPP name].                                                                                              | 5       |                   | Agent is Agent acting on behalf of the AISP |
| Checkboxes       | Current Account — 48-59-60 72346879 (checked); Savings Account — 10-59-60 78901234; Credit Card Account — 3456 8126 2193 8271                                                                       |         |                   |                                             |
| Disclosure       | Review the information you will be sharing — Your Account Details, Your Regular Payments, Your Account Transactions, Your Statements, Your Account Features and Benefits, Contact and Party Details |         |                   |                                             |
| Text             | \[TPP name] will get information from your account(s) until: **\[Expiry date]**                                                                                                                     |         |                   |                                             |
| Secondary button | Cancel                                                                                                                                                                                              |         | Request cancelled |                                             |
| Button           | Confirm                                                                                                                                                                                             |         | Returning to AISP |                                             |

## Screen: No eligible accounts

| Setting      | Value                                   |
| ------------ | --------------------------------------- |
| Party        | ASPSP                                   |
| Stage        | Select accounts & request authorisation |
| Source       | Illustrative variation                  |
| Back allowed | No                                      |

| Element    | Text                                                                                                                                             | Roundel | Goes to            | Show when |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------- | ------------------ | --------- |
| Error icon |                                                                                                                                                  |         |                    |           |
| Title      | No accounts available to share                                                                                                                   |         |                    |           |
| Text       | You don't have authority to share information from any \[ASPSP] business accounts. Ask an administrator in your organisation to give you access. |         |                    |           |
| Button     | Return to \[TPP name]                                                                                                                            |         | No accounts shared |           |

## Screen: Organisation does not allow sharing

| Setting      | Value                                   |
| ------------ | --------------------------------------- |
| Party        | ASPSP                                   |
| Stage        | Select accounts & request authorisation |
| Source       | Illustrative variation                  |
| Back allowed | No                                      |

| Element    | Text                                                                                                     | Roundel | Goes to          | Show when |
| ---------- | -------------------------------------------------------------------------------------------------------- | ------- | ---------------- | --------- |
| Error icon |                                                                                                          |         |                  |           |
| Title      | Your organisation does not allow this request                                                            |         |                  |           |
| Text       | Your organisation's settings at \[ASPSP] do not allow account information to be shared with \[TPP name]. |         |                  |           |
| Button     | Return to \[TPP name]                                                                                    |         | Request rejected |           |

## Screen: Returning to AISP

| Setting      | Value                                       |
| ------------ | ------------------------------------------- |
| Party        | Redirect                                    |
| Stage        | Request received by ASPSP for authorisation |
| Source       | Illustrative variation                      |
| Back allowed | No                                          |

| Element | Text                           | Roundel | Goes to        | Show when |
| ------- | ------------------------------ | ------- | -------------- | --------- |
| Spinner |                                |         |                |           |
| Title   | Taking you back to \[TPP name] |         |                |           |
| Text    | You have finished at \[ASPSP]. |         |                |           |
| Button  | Continue                       |         | Access granted |           |

## Screen: Access granted

| Setting         | Value                                                   |
| --------------- | ------------------------------------------------------- |
| Party           | AISP                                                    |
| Stage           | Request received by ASPSP for authorisation             |
| Source          | Published wireframe                                     |
| Back allowed    | No                                                      |
| Outcome         | Success                                                 |
| Outcome summary | The account information request completed successfully. |

| Element          | Text                                                                      | Roundel | Goes to | Show when |
| ---------------- | ------------------------------------------------------------------------- | ------- | ------- | --------- |
| Progress         | Consent (done); Authenticate (done); Complete (current)                   |         |         |           |
| Title            | Thank you                                                                 | 6       |         |           |
| Success icon     |                                                                           |         |         |           |
| Text             | We have received the requested information from your selected account(s). |         |         |           |
| Logo             | \[ASPSP]                                                                  |         |         |           |
| Disclosure       | View the data — Balances and transactions from your selected account(s).  |         |         |           |
| Small print      | We will access your information from your accounts until \[Expiry date].  |         |         |           |
| Secondary button | View Dashboard                                                            |         | Restart |           |
| Button           | View New Plan                                                             |         | Restart |           |

## Screen: Request received

| Setting         | Value                                                                                                     |
| --------------- | --------------------------------------------------------------------------------------------------------- |
| Party           | AISP                                                                                                      |
| Stage           | Request received by ASPSP for authorisation                                                               |
| Source          | Illustrative variation                                                                                    |
| Back allowed    | No                                                                                                        |
| Outcome         | Partial                                                                                                   |
| Outcome summary | The ASPSP has received the request, but it is subject to further internal authorisation by the corporate. |

| Element      | Text                                                                                                                                   | Roundel | Goes to | Show when |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------- | ------- | ------- | --------- |
| Progress     | Consent (done); Authenticate (done); Complete (current)                                                                                |         |         |           |
| Title        | Request received                                                                                                                       | 6       |         |           |
| Pending icon |                                                                                                                                        |         |         |           |
| Text         | \[ASPSP] has received your request to share account information with \[TPP name].                                                      |         |         |           |
| Notice       | Your organisation needs to authorise this request before we can access your account information. We'll let you know when this is done. |         |         |           |
| Logo         | \[ASPSP]                                                                                                                               |         |         |           |
| Button       | View Dashboard                                                                                                                         |         | Restart |           |

## Screen: Request cancelled

| Setting         | Value                                                             |
| --------------- | ----------------------------------------------------------------- |
| Party           | AISP                                                              |
| Stage           | Request received by ASPSP for authorisation                       |
| Source          | Illustrative variation                                            |
| Back allowed    | No                                                                |
| Outcome         | Cancelled                                                         |
| Outcome summary | The PSU cancelled the request. No account information was shared. |

| Element | Text                                                                                | Roundel | Goes to | Show when |
| ------- | ----------------------------------------------------------------------------------- | ------- | ------- | --------- |
| Title   | Request cancelled                                                                   |         |         |           |
| Text    | You cancelled the request. No account information has been shared with \[TPP name]. |         |         |           |
| Button  | Start again                                                                         |         | Restart |           |

## Screen: Could not connect account

| Setting         | Value                                                               |
| --------------- | ------------------------------------------------------------------- |
| Party           | AISP                                                                |
| Stage           | Request received by ASPSP for authorisation                         |
| Source          | Illustrative variation                                              |
| Back allowed    | No                                                                  |
| Outcome         | Failed                                                              |
| Outcome summary | The ASPSP could not authenticate the PSU, so no access was granted. |

| Element    | Text                                                                                       | Roundel | Goes to | Show when |
| ---------- | ------------------------------------------------------------------------------------------ | ------- | ------- | --------- |
| Error icon |                                                                                            |         |         |           |
| Title      | We couldn't connect your account                                                           |         |         |           |
| Text       | \[ASPSP] could not confirm your identity, so no information was shared. You can try again. |         |         |           |
| Button     | Try again                                                                                  |         | Restart |           |

## Screen: No accounts shared

| Setting         | Value                                                                                     |
| --------------- | ----------------------------------------------------------------------------------------- |
| Party           | AISP                                                                                      |
| Stage           | Request received by ASPSP for authorisation                                               |
| Source          | Illustrative variation                                                                    |
| Back allowed    | No                                                                                        |
| Outcome         | Consent issue                                                                             |
| Outcome summary | The PSU had no accounts they were authorised to share, so consent could not be completed. |

| Element    | Text                                                                                                                               | Roundel | Goes to | Show when |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------- | ------- | --------- |
| Error icon |                                                                                                                                    |         |         |           |
| Title      | No accounts were shared                                                                                                            |         |         |           |
| Text       | \[ASPSP] told us you are not authorised to share any business accounts. Contact your organisation's administrator, then try again. |         |         |           |
| Button     | Start again                                                                                                                        |         | Restart |           |

## Screen: Request rejected

| Setting         | Value                                                               |
| --------------- | ------------------------------------------------------------------- |
| Party           | AISP                                                                |
| Stage           | Request received by ASPSP for authorisation                         |
| Source          | Illustrative variation                                              |
| Back allowed    | No                                                                  |
| Outcome         | Rejected                                                            |
| Outcome summary | The ASPSP rejected the request because of the corporate's settings. |

| Element    | Text                                                                                                          | Roundel | Goes to | Show when |
| ---------- | ------------------------------------------------------------------------------------------------------------- | ------- | ------- | --------- |
| Error icon |                                                                                                               |         |         |           |
| Title      | Request not approved                                                                                          |         |         |           |
| Text       | \[ASPSP] did not approve the request because of your organisation's settings. No information has been shared. |         |         |           |
| Button     | Start again                                                                                                   |         | Restart |           |

## Screen: Account provider unavailable

| Setting         | Value                                                                     |
| --------------- | ------------------------------------------------------------------------- |
| Party           | AISP                                                                      |
| Stage           | Authentication                                                            |
| Source          | Illustrative variation                                                    |
| Outcome         | Error                                                                     |
| Outcome summary | A technical error stopped the PSU reaching the ASPSP. Nothing was shared. |

| Element          | Text                                                                              | Roundel | Goes to                 | Show when |
| ---------------- | --------------------------------------------------------------------------------- | ------- | ----------------------- | --------- |
| Error icon       |                                                                                   |         |                         |           |
| Title            | \[ASPSP] is not available right now                                               |         |                         |           |
| Text             | We couldn't connect to \[ASPSP]. Nothing has been shared. Please try again later. |         |                         |           |
| Secondary button | Choose another provider                                                           |         | Select account provider |           |
| Button           | Try again                                                                         |         | Restart                 |           |
