---
title: 'Wireframes: Confirmation of Funds Yes / No Response'
excerpt: >-
  Configure closed-loop and open-loop background funds checks and distinguish
  three simulated outcomes.
hidden: true
---
Configure a simulation of the issuer’s background funds check. The screens are teaching views, not extra customer steps. All sample identifiers and outcomes are illustrative; no real transaction or funds check is sent.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Confirmation of Funds Yes / No Response |
| Service | CBPII |
| Guidance page | confirmation-of-funds-y-n-response |
| Start screen | Card transaction |
| TPP role | CBPII |
| TPP name | Lumen Cards |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Start card transaction | CBPII |
| Show background request | CBPII |
| Show background result | ASPSP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Network | Closed loop | Yes | Use published request and response callouts 1 and 2. |
| Network | Open loop | | Use published request and response callouts 3 and 4. |
| Scenario | Yes | Yes | The account provider confirms funds cover the amount. |
| Scenario | No | | The account provider confirms funds do not cover the amount. |
| Scenario | Unable to respond | | No funds result is established. |

## Routes

| From screen | Control | When | Go to |
| --- | --- | --- | --- |
| Background request | View result | Scenario is No | Funds not available |
| Background request | View result | Scenario is Unable to respond | Availability unknown |

## Screen: Card transaction

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Start card transaction |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Start a sample card transaction | | |
| Data row | Transaction — DEMO-TXN-1042 | | |
| Data row | Amount — GBP 24.50 | | |
| Text | This example assumes you already gave permission for [TPP name] to request checks and [ASPSP] to respond. | | |
| Button | Start sample transaction | | Background request |

## Screen: Background request

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Show background request |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Background request to [ASPSP] | 1 | | Network is Closed loop |
| Title | Background request to [ASPSP] | 3 | | Network is Open loop |
| Data row | Existing consent ID — DEMO-CONSENT-401 | | | |
| Data row | Amount and currency — GBP 24.50 | | | |
| Data row | Issuer request reference — DEMO-REQ-1042-01 | | | |
| Text | The issuer’s unique request reference links this check to transaction DEMO-TXN-1042. | | | |
| Button | View result | | Funds available | |

## Screen: Funds available

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Show background result |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The check returned Yes. No payment outcome was established. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Yes — funds cover the amount | 2 | | Network is Closed loop |
| Title | Yes — funds cover the amount | 4 | | Network is Open loop |
| Data row | Account provider response ID — DEMO-RES-901 | | | |
| Text | This is an availability result, not a hold on funds or a payment confirmation. | | | |
| Button | Start again | | Restart | |

## Screen: Funds not available

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Show background result |
| Source | Illustrative variation |
| Outcome | Success |
| Outcome summary | The check completed with No. Funds do not cover the requested amount. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | No — funds do not cover the amount | 2 | | Network is Closed loop |
| Title | No — funds do not cover the amount | 4 | | Network is Open loop |
| Data row | Account provider response ID — DEMO-RES-902 | | | |
| Notice | The account provider should notify the customer of a No, subject to the customer’s negative-alert preference. | | | |
| Button | Start again | | Restart | |

## Screen: Availability unknown

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Show background result |
| Source | Illustrative variation |
| Outcome | Failed |
| Outcome summary | No yes/no response was returned. Availability is unknown. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Unable to respond — availability unknown | | |
| Notice | In this example the check timed out before a funds result was returned. The guideline recommends that the account provider notify the customer and give the reason. | | |
| Button | Start again | | Restart |