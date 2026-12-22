---
title: 'Wireframes: Re-Authentication of CoF Access at the ASPSP'
excerpt: >-
  Configure the issuer and account provider screens for restoring funds-check
  access.
hidden: true
---
Configure a simulation that restores funds-check access after an account provider invalidates the previous access token. Screen copy, account details and dates are illustrative. The simulation never requests real credentials, issues a token or checks funds.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Re-Authentication of CoF Access at the ASPSP |
| Service | CBPII |
| Guidance page | re-authentication-of-cof-access |
| Start screen | Access needs restoring |
| TPP role | CBPII |
| TPP name | Lumen Cards |
| ASPSP name | Global Bank |
| Expiry date | 30 June 2027 |

## Stages

| Stage | Party |
| --- | --- |
| Review restoration | CBPII |
| Re-authenticate | ASPSP |
| Review and decide | ASPSP |
| Show restoration status | CBPII |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Consent duration | Ongoing | Yes | Show that existing consent is ongoing. |
| Consent duration | Time-limited | | Show the same sample expiry at the issuer and account provider. |

## Screen: Access needs restoring

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Review restoration |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Restore access for funds checks | 1 | |
| Text | [ASPSP] ended our previous access. To restore it, authenticate with [ASPSP] and review your permission there. | 2 | |
| Button | Review details | | Review issuer consent |

## Screen: Review issuer consent

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Review restoration |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Let [TPP name] request funds checks again | 4 | | |
| Data row | Original account — [ASPSP] current account ending 1234 | | | |
| Data row | Consent duration — Ongoing until revoked | | | Consent duration is Ongoing |
| Data row | Consent expires — [Expiry date] | | | Consent duration is Time-limited |
| Text | When you start a card transaction, we can ask whether your account covers that amount. We receive only yes or no and do not store or reuse the answer. You can withdraw permission in your card issuer’s consent settings. | 3 | | |
| Button | Agree and go to [ASPSP] | | Redirect to bank | |
| Secondary button | Cancel | | Access not restored | |

## Screen: Redirect to bank

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Re-authenticate |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | 5 | |
| Button | Continue to simulate the redirect | | Authenticate with bank |

## Screen: Authenticate with bank

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Re-authenticate |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Confirm it’s you to restore funds-check access | 7 | |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | 6 | |
| Button | Authenticate | | Review bank consent |

## Screen: Review bank consent

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Review and decide |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Let [ASPSP] answer funds checks from [TPP name] again | 8 | | |
| Data row | Requesting card issuer — [TPP name] | | | |
| Data row | Account — Current account ending 1234 | | | |
| Data row | Consent duration — Ongoing until revoked | | | Consent duration is Ongoing |
| Data row | Consent expires — [Expiry date] | | | Consent duration is Time-limited |
| Text | We answer only yes or no for the requested amount. We won’t share your balance or hold funds. Revoke permission in your Access Dashboard, where you may also be able to view request history. | 9 | | |
| Text | Proceed to restore access, or cancel to return without restoring it. | 10 | | |
| Button | Proceed | | Return to issuer | |
| Button | Cancel | | Return without restoration | |

## Screen: Return to issuer

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show restoration status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | 11 | |
| Button | Continue to simulate the return | | Access restored |

## Screen: Return without restoration

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show restoration status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] without restoring access | | |
| Button | Continue to simulate the return | | Access not restored |

## Screen: Access restored

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Show restoration status |
| Back allowed | No |
| Outcome | Success |
| Outcome summary | Access for future funds checks was restored in the simulation. No funds check ran. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Funds-check access restored | 12 | |
| Text | We can request future checks for your selected account. We haven’t checked your funds. | | |
| Button | Start again | | Restart |

## Screen: Access not restored

| Setting | Value |
| --- | --- |
| Party | CBPII |
| Stage | Show restoration status |
| Source | Illustrative variation |
| Back allowed | No |
| Outcome | Cancelled |
| Outcome summary | The customer stopped before access was restored. No funds check ran. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Funds-check access not restored | | |
| Button | Start again | | Restart |