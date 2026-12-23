---
title: 'Wireframes: Combined CBPII'
excerpt: >-
  Configure one interactive journey for consent setup, funds-check responses and
  access restoration.
hidden: true
---
Use these screen definitions to simulate all three CBPII variants without changing the individual wireframe pages. All screens use sample information.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Combined CBPII |
| Service | CBPII |
| Guidance page | combined-cbpii |
| Start screen | Start |
| TPP role | CBPII |
| TPP name | Lumen Cards |
| ASPSP name | Global Bank |
| Expiry date | 30 June 2027 |

## Stages

| Stage | Party |
| --- | --- |
| Start | CBPII |
| Review issuer details | CBPII |
| Authenticate | ASPSP |
| Review bank permission | ASPSP |
| Inspect background request | CBPII |
| Confirm outcome | CBPII |

## Options

| Option | Choice | Default | Available when | Description |
| --- | --- | --- | --- | --- |
| Variant | Consent setup | Yes | | Set up permission for the issuer to request checks and the bank to answer. |
| Variant | Yes / No response | | | Simulate a background check for a sample card transaction. |
| Variant | Re-authentication | | | Restore access after the bank invalidates the previous access token. |
| Consent duration | Ongoing | Yes | Variant is not Yes / No response | Consent is ongoing until revoked. |
| Consent duration | Time-limited | | Variant is not Yes / No response | Consent expires on the sample date. |
| Consent duration | Not applicable | | Variant is Yes / No response | This variant assumes permissions are already in place. |
| Network | Closed loop | Yes | Variant is Yes / No response | Published request and response callouts 1 and 2. |
| Network | Open loop | | Variant is Yes / No response | Published request and response callouts 3 and 4. |
| Network | Not applicable | | Variant is not Yes / No response | No card transaction runs. |
| Scenario | Yes | Yes | Variant is Yes / No response | Funds cover the requested amount. |
| Scenario | No | | Variant is Yes / No response | Funds do not cover the requested amount. |
| Scenario | Unable to respond | | Variant is Yes / No response | No availability result is established. |
| Scenario | Not applicable | | Variant is not Yes / No response | Choose Proceed or Cancel on the relevant screen. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Background request | View result | Scenario is No | Funds not available |
| Background request | View result | Scenario is Unable to respond | Availability unknown |

## Screen: Start

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Start |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Enter your account details | 16 | | Variant is Consent setup |
| Small print | Simulator: these example fields are prefilled and cannot be edited. Do not enter real account details. | | | Variant is Consent setup |
| Data row | Name — John Smith | | | Variant is Consent setup |
| Data row | Sort code — 01-02-24 | | | Variant is Consent setup |
| Data row | Account number — 98765432 | | | Variant is Consent setup |
| Secondary button | Cancel | | Permission not completed | Variant is Consent setup |
| Button | Confirm | | Review issuer details | Variant is Consent setup |
| Title | Funds-check access unavailable | 14 | | Variant is Re-authentication |
| Text | [ASPSP] ended our previous access to check funds. To restore it, confirm your identity with [ASPSP] and review your permission there. | 15 | | Variant is Re-authentication |
| Secondary button | Cancel | | Permission not completed | Variant is Re-authentication |
| Button | Proceed | | Review issuer details | Variant is Re-authentication |
| Title | Start a sample card transaction | | | Variant is Yes / No response |
| Data row | Transaction — DEMO-TXN-1042 | | | Variant is Yes / No response |
| Data row | Amount — GBP 24.50 | | | Variant is Yes / No response |
| Text | This example assumes you already gave [TPP name] permission to request checks and [ASPSP] permission to answer. | | | Variant is Yes / No response |
| Button | Start sample transaction | | Background request | Variant is Yes / No response |


## Screen: Review issuer details

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Review issuer details |
| Source | Illustrative variation |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Let [TPP name] request funds checks | 1 | | Variant is Consent setup |
| Title | Refresh funds-check access | 1 | | Variant is Re-authentication |
| Data row | Name — John Smith | | | Variant is Consent setup |
| Data row | Sort code — 01-02-24 | | | Variant is Consent setup |
| Data row | Account number — 98765432 | | | Variant is Consent setup |
| Data row | Original account — [ASPSP] current account ending 5432 | | | Variant is Re-authentication |
| Data row | Consent duration — Ongoing until revoked | | | Consent duration is Ongoing |
| Data row | Consent expires — [Expiry date] | | | Consent duration is Time-limited |
| Text | After you start a card transaction, we can ask whether this account covers that amount. We receive only yes or no. We do not see your balance, store the answer or reuse it for another transaction. You can withdraw permission in your card issuer's consent settings. | 8 | | |
| Text | If you agree, [TPP name] can request these checks. Next, [ASPSP] will ask separately for permission to respond. | | | Variant is Consent setup |
| Text | Review the original account and the permission duration before continuing to [ASPSP] to restore access. | | | Variant is Re-authentication |
| Secondary button | Back | | Start | |
| Button | I Allow | | Redirect to bank | Variant is Consent setup |
| Button | Refresh | | Redirect to bank | Variant is Re-authentication |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | 9 | |
| Button | Continue (simulator) | | Authenticate at bank |

## Screen: Authenticate at bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Confirm it's you to set up funds checks | 10 | | Variant is Consent setup |
| Title | Confirm it's you to restore access | 10 | | Variant is Re-authentication |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 2 | | |
| Button | Authenticate | | Review bank permission | |

## Screen: Review bank permission

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review bank permission |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Funds availability | 3 | | |
| Data row | Requesting card issuer — [TPP name] | | | |
| Data row | Account name — Current account | | | |
| Data row | Sort code — 01-02-24 | | | Variant is Consent setup |
| Data row | Account number — 98765432 | | | Variant is Consent setup |
| Data row | Original account — Ending 5432 | | | Variant is Re-authentication |
| Data row | Consent duration — Ongoing until revoked | | | Consent duration is Ongoing |
| Data row | Consent expires — [Expiry date] | | | Consent duration is Time-limited |
| Text | We answer only yes or no for the requested amount. We don't share your balance or hold funds. You can revoke permission in your Access Dashboard and see request history there if available. | 11 | | |
| Text | Choose I Allow to let [ASPSP] answer requests from [TPP name], or Cancel to return without giving permission. | 12 | | Variant is Consent setup |
| Text | Choose Confirm to restore access, or Cancel to return without restoring it. | 12 | | Variant is Re-authentication |
| Button | Cancel | | Return after cancellation | |
| Button | I Allow | | Return to issuer | Variant is Consent setup |
| Button | Confirm | | Return to issuer | Variant is Re-authentication |

## Screen: Return to issuer

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 13 | |
| Button | Continue (simulator) | | Permission confirmed |

## Screen: Return after cancellation

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] after cancellation | 13 | |
| Button | Continue (simulator) | | Permission not completed |

## Screen: Permission confirmed

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Success |
| Outcome summary | The selected setup or restoration completed. No funds check ran. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | You are now fully set up | 4 | | Variant is Consent setup |
| Text | Both permissions are in place. No funds check ran. | | | Variant is Consent setup |
| Title | Thank you | 4 | | Variant is Re-authentication |
| Text | [TPP name] can request future checks for your original account again. No funds check ran. | | | Variant is Re-authentication |
| Data row | Account — [ASPSP] current account ending 5432 | | | |
| Data row | Consent expires — [Expiry date] | | | Consent duration is Time-limited |
| Text | You can manage or revoke permission in the card issuer's consent settings. | | | |
| Small print | Simulator: Finish returns to the start. The original restoration wireframe takes the customer to Connected Accounts. | | | Variant is Re-authentication |
| Small print | Simulator: Finish returns to the start. | | | Variant is Consent setup |
| Button | Finish | | Restart | |

## Screen: Permission not completed

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Cancelled |
| Outcome summary | You cancelled before setup or restoration completed. No funds check ran. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Funds checks not set up | | | Variant is Consent setup |
| Title | Funds-check access not restored | | | Variant is Re-authentication |
| Button | Start again | | Restart | |

## Screen: Background request

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Inspect background request |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Closed-loop background request to [ASPSP] | 5 | | Network is Closed loop |
| Title | Open-loop background request to [ASPSP] | 5 | | Network is Open loop |
| Data row | Card transaction route — Merchant → [TPP name] | | | Network is Closed loop |
| Data row | Card transaction route — Merchant → Merchant acquirer → Card scheme → [TPP name] | | | Network is Open loop |
| Data row | Funds-check route — [TPP name] → [ASPSP] | | | |
| Data row | Existing consent ID — DEMO-CONSENT-401 | | | |
| Data row | Amount and currency — GBP 24.50 | | | |
| Data row | Issuer request reference — DEMO-REQ-1042-01 | | | |
| Text | [TPP name] sends the request after the customer starts the transaction. The issuer reference links the check to DEMO-TXN-1042. This is a simulator view of the background exchange; the customer takes no action here. | | | |
| Button | View result | | Funds available | |

## Screen: Funds available

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The check completed with Yes. No payment outcome was established. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Yes — funds cover the amount | 6 | |
| Data row | Funds-check response route — [ASPSP] → [TPP name] | | |
| Data row | Account provider response ID — DEMO-RES-901 | | |
| Text | [ASPSP] returns this answer to [TPP name] in the background, without materially delaying the card transaction. No customer action is needed. | | |
| Text | This result does not disclose the account balance, reserve funds or confirm payment. | | |
| Button | Start again | | Restart |

## Screen: Funds not available

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The check completed with No. Funds do not cover the requested amount. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | No — funds do not cover the amount | 6 | |
| Data row | Funds-check response route — [ASPSP] → [TPP name] | | |
| Data row | Account provider response ID — DEMO-RES-902 | | |
| Text | [ASPSP] returns this answer to [TPP name] in the background, without materially delaying the card transaction. No customer action is needed. | | |
| Notice | Example bank notification: Your current account ending 5432 did not have enough funds for the GBP 24.50 card check. | | |
| Small print | The bank should notify customers of a No unless they have turned off negative-response alerts. This simulator sends no notification. | | |
| Button | Start again | | Restart |

## Screen: Availability unknown

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Confirm outcome |
| Source | Illustrative variation |
| Outcome | Technical error |
| Outcome summary | No yes/no response was returned, so availability is unknown. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Unable to respond — availability unknown | 7 | |
| Text | The background check did not return a yes or no answer. No customer action is part of the check. | | |
| Notice | Example bank notification: We could not check funds for the GBP 24.50 card transaction because the check timed out. We do not know whether funds were available. | | |
| Small print | The bank should notify the customer and give the reason it could not respond. This simulator sends no notification. | | |
| Button | Start again | | Restart |