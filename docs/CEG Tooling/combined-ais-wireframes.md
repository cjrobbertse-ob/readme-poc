---
title: 'Wireframes: Combined AIS'
excerpt: >-
  Configure one AIS simulator with conditional options for consent and corporate
  access.
hidden: true
---
Use these screen definitions to run both AIS variants in one simulator. The screens use sample data and do not authenticate anyone or share account information.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Combined AIS |
| Service | AIS |
| Guidance page | combined-ais |
| Start screen | Select account provider |
| TPP role | AISP |
| TPP name | Lumen Business |
| Agent name | Northgate Advisory |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Select provider | AISP |
| Review request and consent | AISP |
| Authenticate | ASPSP |
| Select accounts | ASPSP |
| Confirm outcome | AISP |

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
| Stage | Select provider |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Select your account provider | | | |
| Search | Search for your account provider | | | Variant is Account Information Consent |
| Search | Search for your account provider | 9 | | Variant is Corporate AIS access |
| Bank list | Global Bank; Safe Bank; Right Bank | 1 | | Variant is Account Information Consent |
| Bank list | Global Bank; Safe Bank; Right Bank; Diamond Bank | | | Variant is Corporate AIS access |
| Button | Continue | | Review request | |

## Screen: Review request

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Review request and consent |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review what you'll share | | | |
| Text | [TPP name] is requesting access to your account information. | 2 | | Agent is No agent |
| Text | [Agent name] is requesting access to your account information on behalf of [TPP name]. | 2 | | Agent is Agent acting for the AISP |
| Text | We use your balances and transactions to show your cash flow. No other parties have access in this example. | | | Variant is Account Information Consent |
| Text | We use your business account information to show balances and cash-flow forecasts. | | | Variant is Corporate AIS access |
| Data cluster list | Your Account Details — Account name and currency; Your Account Transactions — Transaction dates, amounts and references | 3 | | Variant is Account Information Consent |
| Data cluster list | Your Account Details — Account name, currency and identifiers; Your Regular Payments — Direct debits, standing orders, payees and scheduled payments; Your Account Transactions — Amounts, dates and references; Your Statements — Statement details; Your Account Features and Benefits — Product details, fees, charges and interest; Contact and Party Details — Account holder name and contact details | 3 | | Variant is Corporate AIS access |
| Text | This example requests the last 90 days of transactions. Consent expires 12 months after you grant it. | | | Variant is Account Information Consent |
| Text | Sample corporate access period: 19 April 2026 to 20 April 2027. | | | Variant is Corporate AIS access |
| Info | Reconfirm consent with us every 90 days if you keep using the service — You don't need to log in to the bank routinely to reconfirm. The bank may still ask you to authenticate in permitted circumstances. | 4 | | |
| Button | Give consent and continue | | Redirect to bank | |
| Secondary button | Cancel | | Request cancelled | |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | | |
| Text | You'll authenticate with [ASPSP] and choose the accounts you want to share. | 5 | |
| Button | Continue | | Authenticate at bank |

## Screen: Authenticate at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Authenticate with [ASPSP] | | | |
| Text | [TPP name] requested access to your account information. | 10 | | Agent is No agent |
| Text | [Agent name] requested access on behalf of [TPP name]. | 10 | | Agent is Agent acting for the AISP |
| Small print | This is a simulation. Do not enter real credentials or scan the illustrative code. | | | |
| Biometric | Simulate approving the request with biometrics in the banking app. | | | Authentication is Biometric in banking app |
| QR code | Illustrative QR code for the banking app. | | | Authentication is Scan a QR code with banking app |
| Text | In a live browser journey, the bank asks for a password and one-time passcode. No input is needed here. | | | Authentication is Password and one-time passcode |
| Button | Continue | | Select accounts | Authentication is Simulated bank authentication |
| Button | Simulate biometric approval | | Select accounts | Authentication is Biometric in banking app |
| Button | Simulate scanning the code | | Select accounts | Authentication is Scan a QR code with banking app |
| Button | Simulate browser authentication | | Select accounts | Authentication is Password and one-time passcode |
| Secondary button | Cancel | | Request cancelled | |

## Screen: Select accounts

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Select accounts |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Choose which accounts to share with [TPP name] | 6 | | Agent is No agent |
| Title | Choose which accounts to share with [Agent name], acting for [TPP name] | 6 | | Agent is Agent acting for the AISP |
| Account list | Current account; Savings account | | | Variant is Account Information Consent |
| Account list | Business current account (checked); Business savings account; Business credit card | | | Variant is Corporate AIS access |
| Disclosure | Review the information you'll share — Account details and transactions | 11 | | Variant is Account Information Consent |
| Disclosure | Review the information you'll share — Account details, regular payments, transactions, statements, features and benefits, and contact and party details | | | Variant is Corporate AIS access |
| Button | Confirm selected accounts | | Return to AISP | |
| Secondary button | Cancel | | Request cancelled | |

## Screen: Return to AISP

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Returning you to [TPP name] | | | |
| Text | Your accounts are selected. Select Continue to simulate the return. | 12 | | Variant is Account Information Consent |
| Text | Your accounts are selected. Select Continue to simulate the return. | | | Variant is Corporate AIS access and Scenario is not Request received – awaiting corporate authorisation |
| Text | The account provider has received your request. Select Continue to see its status. | | | Scenario is Request received – awaiting corporate authorisation |
| Button | Continue | | Access granted | |

## Screen: Access granted

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The AISP received the requested information from the selected accounts. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Your accounts are connected | 7 | | Variant is Account Information Consent |
| Title | Your accounts are connected | 13 | | Variant is Corporate AIS access |
| Text | [TPP name] received the requested account information. | | | |
| Button | Start again | | Restart | |

## Screen: Request received

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Partial |
| Outcome summary | The request is awaiting further corporate authorisation. No account information has been shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Request received | 8 | |
| Notice | Your organisation needs to authorise the request before [TPP name] can access account information. | | |
| Button | Start again | | Restart |

## Screen: Authentication failed

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Failed |
| Outcome summary | The bank could not authenticate you. No data was shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | We couldn't authenticate you | | |
| Button | Start again | | Restart |

## Screen: No eligible accounts

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Consent issue |
| Outcome summary | You have no business accounts you are authorised to share. No data was shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | No accounts available to share | | |
| Text | Contact your organisation's administrator to check your permissions. | | |
| Button | Start again | | Restart |

## Screen: Organisation rejects request

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Rejected |
| Outcome summary | Organisation policy blocks this request. No data was shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Your organisation doesn't allow this request | | |
| Button | Start again | | Restart |

## Screen: Account provider unavailable

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Error |
| Outcome summary | The AISP could not reach the account provider. No data was shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | [ASPSP] is unavailable | | |
| Button | Try again | | Restart |

## Screen: Request cancelled

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | You cancelled the request. No data was shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Request cancelled | | |
| Button | Start again | | Restart |