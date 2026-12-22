---
title: 'Wireframes: Consent for Confirmation of Funds'
excerpt: >-
  Configure mock issuer consent, bank authentication and consent, and setup
  outcomes.
hidden: true
---
Configure a simulated consent journey between a card issuer and an account provider. All accounts, dates and screen copy are illustrative. No real consent, funds check or payment is submitted.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Consent for Confirmation of Funds – CoF |
| Service | CBPII |
| Guidance page | consent-for-confirmation-of-funds |
| Start screen | Review issuer consent |
| TPP role | CBPII |
| TPP name | Lumen Cards |
| ASPSP name | Global Bank |
| Expiry date | 30 June 2027 |

## Stages

| Stage | Party |
| --- | --- |
| Consent to requests | CBPII |
| Authenticate | ASPSP |
| Consent to responses | ASPSP |
| Show setup status | CBPII |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Consent duration | Ongoing | Yes | The sample consent has no expiry date and can be revoked. |
| Consent duration | Time-limited | | The issuer and account provider show the same sample expiry. |

## Screen: Review issuer consent

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Consent to requests |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Let [TPP name] request funds checks | 3 | | |
| Data row | Selected account — [ASPSP] current account ending 1234 | 1 | | |
| Data row | Consent duration — Ongoing until revoked | | | Consent duration is Ongoing |
| Data row | Consent expires — [Expiry date] | | | Consent duration is Time-limited |
| Text | When you start a card transaction, we can ask whether this account has enough funds for that amount. We receive only yes or no. We do not store or reuse the answer. You can withdraw permission in your card issuer’s consent settings. | 2 | | |
| Text | Next, [ASPSP] will ask separately for permission to respond. | | | |
| Button | Agree and go to [ASPSP] | | Redirect to bank | |
| Secondary button | Cancel | | Not set up | |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | 4 | |
| Button | Continue to simulate the redirect | | Authenticate with bank |

## Screen: Authenticate with bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Confirm it’s you to continue setting up funds checks | 6 | |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 5 | |
| Button | Authenticate | | Review bank consent |

## Screen: Review bank consent

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Consent to responses |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Let [ASPSP] answer funds checks from [TPP name] | 7 | | |
| Data row | Requesting card issuer — [TPP name] | | | |
| Data row | Account — Current account ending 1234 | | | |
| Data row | Consent duration — Ongoing until revoked | | | Consent duration is Ongoing |
| Data row | Consent expires — [Expiry date] | | | Consent duration is Time-limited |
| Text | We answer only yes or no for the requested amount. We won’t share your balance or hold funds. You can revoke permission in your Access Dashboard and view request history there if available. | 8 | | |
| Text | Proceed to give permission, or cancel to return without giving permission. | 9 | | |
| Button | Proceed | | Return to issuer | |
| Button | Cancel | | Return without consent | |

## Screen: Return to issuer

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show setup status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 10 | |
| Button | Continue to simulate the return | | Funds checks set up |

## Screen: Return without consent

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show setup status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] without bank consent | | |
| Button | Continue to simulate the return | | Not set up |

## Screen: Funds checks set up

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Show setup status |
| Back allowed | No |
| Outcome | Success |
| Outcome summary | Both permissions are in place in the simulation. No funds check was made. |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Funds checks set up | 11 | | |
| Data row | Account — [ASPSP] current account ending 1234 | | | |
| Data row | Consent expires — [Expiry date] | | | Consent duration is Time-limited |
| Text | This confirms setup only. We haven’t checked whether funds are available. | | | |
| Button | Start again | | Restart | |

## Screen: Not set up

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Show setup status |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Cancelled |
| Outcome summary | Setup was cancelled before the account provider received permission to respond. No funds check was made. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Funds checks not set up | | |
| Button | Start again | | Restart |