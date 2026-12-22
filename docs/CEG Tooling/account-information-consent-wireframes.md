---
title: 'Wireframes: Account Information Consent'
excerpt: >-
  Configure the screens, routes, and numbered guidance markers for the Account
  Information Consent journey.
hidden: true
---
Use these tables to configure the interactive Account Information Consent journey. The numbered markers (roundels) refer to the published CEG wireframe; simulated screens and copy do not add requirements.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Account Information Consent |
| Service | AIS |
| Guidance page | account-information-consent |
| Start screen | Select account provider |
| TPP role | AISP |
| TPP name | Lumen Business |
| Agent name | Northgate Advisory |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Select account provider | AISP |
| Review data request and give consent | AISP |
| Authenticate | ASPSP |
| Select accounts | ASPSP |
| Return to AISP | ASPSP |
| Confirm outcome | AISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Agent | No agent | Yes | The AISP deals with the customer directly. |
| Agent | Agent acting for the AISP | | The agent is the customer-facing entity. |
| Scenario | Access granted | Yes | Follow the successful consent and account selection path. |
| Scenario | Authentication fails | | Follow an illustrative failure path. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Authenticate with account provider | Continue | Scenario is Authentication fails | Authentication failed |

## Screen: Select account provider

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Select account provider |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Select your account provider | | |
| Search | Search for your account provider | 1 | |
| Bank list | Global Bank; Safe Bank; Right Bank | | |
| Button | Continue | | Review data request |

## Screen: Review data request

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Review data request and give consent |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review what you’ll share | | | |
| Text | [TPP name] uses your balances and transactions to show your cash flow. No other parties will have access in this example. | 2 | | Agent is No agent |
| Text | [Agent name] acts on behalf of [TPP name]. We use your balances and transactions to show your cash flow. No other parties will have access in this example. | 2 | | Agent is Agent acting for the AISP |
| Data cluster list | Your Account Details — Account name and currency; Your Account Transactions — Transaction dates, amounts and references | 3 | | |
| Text | This request covers the last 90 days of transactions. In this example, your consent expires 12 months after you grant it. | | | |
| Info | If you keep using this service, reconfirm your consent with us every 90 days — You don’t need to log in to your bank routinely to reconfirm. Your bank may still ask you to authenticate in permitted circumstances. | 4 | | |
| Button | Give consent and continue | | Redirect to account provider | |
| Secondary button | Cancel | | Request cancelled | |

## Screen: Redirect to account provider

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | | |
| Text | You’ll authenticate with [ASPSP] to access your accounts. | 5 | |
| Button | Continue | | Authenticate with account provider |

## Screen: Authenticate with account provider

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Authenticate with [ASPSP] | | | |
| Text | [TPP name] requested access to your account information. | 6 | | Agent is No agent |
| Text | [Agent name] requested access on behalf of [TPP name]. | 6 | | Agent is Agent acting for the AISP |
| Small print | Authentication is simulated. Don’t enter real credentials. | | | |
| Button | Continue | | Select accounts | |
| Secondary button | Cancel | | Request cancelled | |

## Screen: Select accounts

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Select accounts |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose which accounts to share with [TPP name] | | |
| Account list | Current account; Savings account | | |
| Disclosure | Review the information you’ll share — Your Account Details and Your Account Transactions | 7 | |
| Button | Share selected accounts | 8 | Return to AISP |
| Secondary button | Cancel | | Request cancelled |

## Screen: Return to AISP

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Return to AISP |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Accounts selected | | |
| Text | Your request was successful. We’ll automatically take you back to [TPP name]. | 9 | |
| Small print | Select Continue to simulate the automatic return. | | |
| Button | Continue | | Access granted |

## Screen: Access granted

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Confirm outcome |
| Back allowed | No |
| Outcome | Success |
| Outcome summary | The account information request completed successfully. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Your accounts are connected | 10 | |
| Text | [TPP name] received the requested information from your selected accounts. | | |
| Button | Start again | | Restart |

## Screen: Authentication failed

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Source | Illustrative variation |
| Outcome | Failed |
| Outcome summary | Authentication failed. No account information was shared. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | We couldn’t authenticate you | | |
| Button | Start again | | Restart |

## Screen: Request cancelled

| Setting | Value |
| --- | --- |
| Party | AISP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Cancelled |
| Outcome summary | The customer cancelled before sharing account information. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Request cancelled | | |
| Text | No account information was shared. | | |
| Button | Start again | | Restart |