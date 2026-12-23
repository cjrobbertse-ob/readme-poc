---
title: 'Interactive journey: Combined CBPII'
excerpt: Select one of three CBPII variants and compare it with its original simulator.
table_of_contents: false
---
Simulate setting up, using or restoring Confirmation of Funds (CoF) access, then compare the outcome with the corresponding original journey.

1. Choose **Consent setup**, **Yes / No response**, or **Re-authentication** under **Variant**.
2. For setup or re-authentication, choose **Ongoing** or **Time-limited**. For the response, choose **Closed loop** or **Open loop** and select **Yes**, **No**, or **Unable to respond**. Controls that do not apply show **Not applicable**. If you change options mid-journey, select **Restart** before continuing.
3. For **Consent setup**, review the prefilled example fields and select **Confirm**. For **Re-authentication**, select **Proceed** and review the original masked account. For **Yes / No response**, start the sample transaction and inspect the network route and background exchange. Those inspection screens are not customer steps.
4. Compare the screens with the published visual. The individual ReadMe simulators are separate adaptations, not the published originals.

| Variant | Published visual | Individual ReadMe simulator |
| --- | --- | --- |
| Consent setup | [Consent setup wireframes](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-5.1.1.-Consent-For-Confirmation-Of-Funds.png) | [Consent for Confirmation of Funds](/docs/interactive-consent-for-confirmation-of-funds) |
| Yes / No response | [Open-loop and closed-loop diagram](https://standards.openbanking.org.uk/wp-content/uploads/2022/05/CBPII-2.1-Confirmation-of-Funds.png) | [Confirmation of Funds Yes / No Response](/docs/interactive-confirmation-of-funds-y-n-response) |
| Re-authentication | [Re-authentication wireframes](https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-5.1.5.-Re-Authentication-Of-Cof-Access-1.png) | [Re-Authentication of CoF Access at the ASPSP](/docs/interactive-re-authentication-of-cof-access) |

No real credentials, tokens, funds checks or payments are involved. See the [validation guide](/docs/validate-combined-cbpii) for expected outcomes.

<CEGJourneyExplorer catalogue="combined-cbpii-catalogue" journey="combined-cbpii-wireframes" />