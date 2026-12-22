---
title: 'Validate: International Payments'
excerpt: >-
  Validate exchange-rate disclosures, charge totals, bank review choices and
  payment confirmation against the published CEG.
hidden: true
---
Compare the SEPA simulation with the [published International Payments guidance](https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/international-payments/latest/) before marking it live.

![Published International Payments wireframe with numbered markers from setup through confirmation](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.6.-International-Payments.png)

1. Select **Indicative rate** and **Complete**. Choose the sample GBP funding account. Verify that the payment provider shows the EUR amount, payee IBAN, destination, priority, reference and funding account at consent. At the bank, check that the rate is labelled indicative, the fee is GBP 2.00, and the total including the fee is labelled an estimate of GBP 85.33.
2. Restart with **Firm quote** and **Missing beneficiary address**. At the bank, select **Use the sample address**. Verify that the address appears at review and that the bank shows the quote’s sample validity period and total debit of GBP 82.00. The simulator does not enforce quote expiry.
3. Verify that **Proceed** and **Cancel** have equal prominence on the same review screen. Select **Proceed** and verify that confirmation shows the actual rate the bank reported (GBP 1 = EUR 1.25), including when the review showed an indicative rate. Check that **Accepted for processing** does not imply settlement. Test both saving and not saving the supplied details.
4. Repeat the bank review and select **Cancel**. Verify that the return to the payment provider ends with **Payment not submitted** and does not offer to save details.

| Stage | Written items and checklist references | Expected result |
| --- | --- | --- |
| Set up payment | 1 → 22; 2 → CX consideration; 4 → 24 | The payment provider shows the payment details, funding account and indicative rate. |
| Consent and redirect | 5 → 8; 6–7 → CX considerations | The customer can verify payee details and knows why they are going to the bank. |
| Authenticate and review | 8 → 19, 1; 9 → 20, 23; 10–14 → CX considerations | The customer can complete missing details and review the quote, charge and total before proceeding or cancelling. |
| Return and show status | 15 and 17 → CX considerations; 16 → 25, 26; 18 → 27 | The payment provider displays the actual rate when returned, reports the latest status and asks for consent before saving supplied details. |

Check item **3** (future-dated payment, checklist **21**) and item **9a** (direct-channel payment limits, checklist **28f**) separately against the [guidance page](/docs/international-payments). The immediate-payment simulator does not test those requirements.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="international-payments-wireframes" />