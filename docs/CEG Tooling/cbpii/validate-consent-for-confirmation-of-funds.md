---
title: 'Validate: Consent for Confirmation of Funds'
excerpt: >-
  Test both consent decisions, duration options and cancellation paths before
  release.
hidden: true
---
Validate both consent steps, the expiry display and the cancellation paths before marking this journey **Live**.

1. Run **Ongoing** and choose **Proceed** at the account provider. Verify the issuer asks to request checks, the account provider authenticates the customer before asking to respond, and neither screen shows an expiry date. The issuer should confirm setup only after both permissions are in place.
2. Run **Time-limited** and choose **Proceed**. Verify the same sample expiry appears at the issuer and account provider and on the success screen.
3. Choose **Cancel** on the account provider’s consent screen. Verify **Proceed** and **Cancel** have equal prominence and the return ends at **Funds checks not set up**. Cancel at the issuer as well and verify that this path never reaches the account provider.
4. Compare the screen markers with the [published guideline](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/consent-for-confirmation-of-funds/latest/). Verify the account provider explains the yes/no response and Access Dashboard revocation, and that no outcome claims that funds were checked, reserved or moved.

| Implementation check outside the simulator | Expected result |
| --- | --- |
| Enter or select an account | The issuer accepts at least one supported identifier format. A selected identifier is masked and a manually entered identifier remains visible for review. |
| Authenticate at the account provider | Strong customer authentication takes no more steps than the account provider’s direct journey. Authentication alone does not grant consent. |
| Enforce the consent scope | The account provider authorises responses only for the named issuer and account. The issuer does not use expired or revoked consent for a new check. |
| Handle a later funds check | The issuer requests a check only for the amount of a transaction the customer starts with the issued instrument. The issuer does not store or reuse the yes/no response. |

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="consent-for-confirmation-of-funds-wireframes" />