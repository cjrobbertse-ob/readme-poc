---
title: 'Validate: Confirmation of Funds Yes / No Response'
excerpt: >-
  Test both networks and three simulated outcomes, then verify timing,
  traceability and concurrency in a live implementation.
hidden: true
---
Validate the two network options and all three simulated outcomes before marking the journey **Live**.

1. Run **Yes** on both networks. Verify the request follows the sample card transaction and includes the existing consent ID, amount and currency, and issuer request reference. Verify the response includes a separate account provider response ID and does not claim payment success or a hold on funds.
2. Run **No** on both networks. Verify the check completes, includes a response ID, and reports that funds do not cover the amount. Confirm the notification is presented as a recommendation subject to the customer’s negative-alert preference, not a response field.
3. Run **Unable to respond** on both networks. Verify the result says availability is unknown and does not show **No**. Confirm any example notification distinguishes failure from insufficient funds and gives a reason.
4. Compare the markers with the [published guideline](https://standards.openbanking.org.uk/customer-experience-guidelines/card-based-payment-instrument-issuers-cbpiis/confirmation-of-funds-y-n-response/latest/): closed loop uses **1 and 2**; open loop uses **3 and 4**. The illustrative failure path has no yes/no response marker.

| Live implementation check | Expected result |
| --- | --- |
| Request timing and scope | No check before the customer initiates the transaction or without the applicable consent. The check uses the transaction amount and currency. |
| Audit tracing | Each request has a unique issuer reference linked to the transaction. Each yes/no response has an ID unique within the account provider’s systems. The timestamp is optional. |
| Response timing | A yes/no response returns immediately and does not materially delay the transaction. |
| Concurrent checks | With the relevant consents in place, checks for different transactions and accounts can overlap. The account provider handles overlapping checks from the same or different issuers, including for the same funding account, without mixing up their responses. |

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="confirmation-of-funds-y-n-response-wireframes" />