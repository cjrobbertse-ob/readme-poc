---
title: 'Validate: Re-Authentication of CoF Access at the ASPSP'
excerpt: >-
  Test masking, duration, authentication, and restoration and cancellation
  outcomes before release.
hidden: true
---
Validate the restoration journey against the [published Open Banking guideline](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/re-authentication-of-cof-access/latest/) before marking it **Live**.

1. Run **Ongoing** and select **Proceed** at the account provider. Verify the issuer explains why access needs restoring and shows the original account with a masked identifier. Verify the account provider shows the named issuer, the same account and ongoing status before the customer makes a separate decision.
2. Run **Time-limited** and select **Proceed**. Verify both review screens show the same sample expiry and the issuer confirms access was restored only after the customer proceeds.
3. Verify **Proceed** and **Cancel** have equal prominence on the account provider’s review screen. Cancel there and check that the return ends at **Funds-check access not restored**. Cancel at the issuer and verify that the journey does not reach the account provider.
4. Check the markers against the guideline. Verify that the account provider explains the yes/no limit and revocation and that neither outcome claims funds were checked, reserved or moved.

| Live implementation check | Expected result |
| --- | --- |
| Trigger and scope | Run this restoration journey when access needs to be restored, not as a routine periodic renewal. Retain the intended issuer and account in the review. |
| Strong customer authentication | Use no more steps than the account provider’s direct channel. Authentication alone does not restore access. |
| Expiry display | Show the applicable expiry or ongoing status. If the issuer changes the expiry, verify the customer sees the applicable date before proceeding. |
| Token and outcomes | Successful restoration establishes a new token for future funds checks. Cancellation does not restore access. Neither path runs a funds check. |

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="re-authentication-of-cof-access-wireframes" />