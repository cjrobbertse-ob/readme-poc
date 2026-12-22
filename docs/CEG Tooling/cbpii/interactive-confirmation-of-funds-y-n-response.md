---
title: 'Interactive journey: Confirmation of Funds Yes / No Response'
excerpt: >-
  Try Yes, No, and Unable to respond on either network without sending a real
  funds check.
table_of_contents: false
---
Simulate a funds check after a customer starts a card transaction with permissions already in place.

1. Choose **Closed loop** or **Open loop**, then choose **Yes**, **No**, or **Unable to respond**.
2. Start the sample transaction and inspect the background request. Check that it includes the existing consent ID, the transaction amount and currency, and the issuer’s request reference.
3. View the result. **Yes** and **No** are completed checks; **Unable to respond** means availability is unknown. Select **Start again** to compare another outcome or network.

The request and result screens expose the background exchange for review. They are not extra customer steps, and the simulator never checks or moves real funds.

<CEGJourneyExplorer catalogue="ceg-journeys-catalogue" journey="confirmation-of-funds-y-n-response-wireframes" />

[Read the guidance](doc:confirmation-of-funds-y-n-response) or [review the callouts](doc:review-confirmation-of-funds-y-n-response).