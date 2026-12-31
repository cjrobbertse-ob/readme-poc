---
title: 'Pilot: CEG library data'
excerpt: >-
  The single data source for the CEG designer pilot. Replace only the contents
  of the JSON block below.
deprecated: false
hidden: true
metadata:
  robots: index
table_of_contents: false
---
This page holds the complete CEG library for the pilot CEG designer and Account Selection at PISP pages. To change it, copy the updated data from the designer and replace the entire contents of the JSON block below in one paste, then save on your branch. Keep this page, its slug and the block itself; change only the data inside the block.

```json
{
  "schema": 1,
  "library": "ceg-poc-library",
  "guidance": [
    {
      "id": "pisp-v4-0-1-item-1",
      "title": "Minimum Set of Parameters",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item1",
      "body": [
        {
          "type": "p",
          "runs": [
            "PISPs ",
            {
              "text": "must",
              "bold": true
            },
            " either allow PSUs to specify the below minimum set of parameters or pre-populate them for the PSUs:"
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Payment Amount and Currency (GBP for UK implementations)."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Payee Account Name."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Payee Account Identification details (e.g. account number and sort code or additionally roll number or full IBAN)."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Payment Reference – This is optional but it is good practice to be populated for a payment."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Any supplementary information required which the ASPSP has published as required and is specific to that ASPSP."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-2",
      "title": "PSU payment Account Selection",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item2",
      "body": [
        {
          "type": "p",
          "runs": [
            "PISPs ",
            {
              "text": "must",
              "bold": true
            },
            " provide PSUs at least one of the following options:"
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Enter their Payer’s payment Account Identification details."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "PISPs must allow PSUs to enter their payment Account Identification details in at least one of the ways specified in the Open Banking Standard V3 Read/Write API Specifications (e.g. account number and sort code – with additional roll number if required, IBAN, PAN, Paym and other formats)."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Select their Account Identification details (this assumes they have been saved previously)."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Select their ASPSP in order to select their PSU payment Account from there later on in the journey."
          ]
        },
        {
          "type": "p",
          "runs": [
            {
              "text": "Note:",
              "italic": true,
              "bold": true
            },
            {
              "text": " In some of the above cases, PISPs may also need PSUs to provide their ASPSP name so that PISPs can check whether ASPSPs will be able to match the account identifier to the underlying PSU payment account.",
              "italic": true
            },
            " ",
            {
              "text": "Note 2: The use of IBAN as an identification of the payer account for UK ASPSPs is not expected to be heavily used as account and sortcode are the main account identifiers used in the UK. IBAN however will be used by non UK ASPSPs implementing Open Banking Standard and offering their services in the UK.",
              "italic": true
            }
          ]
        }
      ],
      "popup": [
        {
          "type": "p",
          "runs": [
            "PSU payment Account Selection PISPs must provide PSUs at least one of the following options: Enter their Payer’s payment Account Identification details. PISPs must allow PSUs to enter their payment Account Identification details in at least one of the ways specified in the Open Banking V3 Read/Write API Specifications (e.g. account number and sort code – with additional roll number if required, IBAN, PAN, Paym and other formats). Select their Account Identification details (this assumes they have been saved previously). Select their ASPSP in order to select their PSU payment Account from there later on in the journey. Note 1: In some of the above cases, PISPs may also need PSUs to provide their ASPSP name so that PISPs can check whether ASPSPs will be able to match the account identifier to the underlying PSU payment account. Note 2: The use of IBAN as an identification of the payer account for UK ASPSPs is not expected to be heavily used as account and sort code are the main account identifiers used in the UK. IBAN however will be used by non UK ASPSPs implementing OBL standards and offering their services in the UK."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-3",
      "title": "PSU Consent to PISP",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item3",
      "body": [
        {
          "type": "p",
          "runs": [
            "PISPs ",
            {
              "text": "must",
              "bold": true
            },
            " request for the PSUs’ consent to the payment in a clear and specific manner. PISPs must display the following information in the consent screen:"
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Payment Amount and Currency (GBP for UK implementations)."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Payee Account Name."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "Payment Reference, and any supplementary info, if it has been entered by PSUs or pre-populated by PISPs in ",
            {
              "text": "item 1",
              "bold": true,
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item1"
            },
            "."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "PSU payment Account Identification and/or the selected ASPSP (based on ",
            {
              "text": "item 2",
              "bold": true,
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item2"
            },
            " options)."
          ]
        },
        {
          "type": "p",
          "runs": [
            {
              "text": "Note:",
              "italic": true,
              "bold": true
            },
            {
              "text": " if PSU payment Account identification is provided by PSUs in ",
              "italic": true
            },
            {
              "text": "item 2",
              "italic": true,
              "bold": true,
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item2"
            },
            {
              "text": ", PISPs could use this to identify and display the ASPSP without having to ask PSUs.",
              "italic": true
            }
          ]
        },
        {
          "type": "p",
          "runs": [
            "For Payee Account Identification details (e.g. account number and sort code or additionally roll number or full IBAN):"
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "If this has been provided by PSUs in ",
            {
              "text": "item 1",
              "bold": true,
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item1"
            },
            ", then PISPs ",
            {
              "text": "must",
              "bold": true
            },
            " also display this in the consent screen to allow PSUs to check and verify correctness."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "If this has been pre-populated by PISPs (e.g. in a eCommerce payment scenario) PISPs ",
            {
              "text": "could",
              "bold": true
            },
            " choose whether to display this information or not."
          ]
        }
      ],
      "popup": [
        {
          "type": "p",
          "runs": [
            "PSU Consent to PISP PISPs must request for the PSUs’ consent to the payment in a clear and specific manner. PISPs must display the following information in the consent screen: •Payment Amount and Currency (GBP for UK implementations). •Payee Account Name. •Payment Reference, and any supplementary info, if it has been entered by PSUs or pre-populated by PISPs in item #1. •PSU payment Account Identification and/or the selected ASPSP (based on item #2 options). •Note: if PSU payment Account identification is provided by PSUs in item #2, PISPs could use this to identify and display the ASPSP without having to ask PSUs. For Payee Account Identification details (e.g. account number and sort code or additionally roll number or full IBAN): •If this has been provided by PSUs in item #1, then PISPs must also display this in the consent screen to allow PSUs to check and verify correctness. •If this has been pre-populated by PISPs (e.g. in a eCommerce payment scenario) PISPs could choose whether to display this information or not."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-4",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item4",
      "body": [
        {
          "type": "p",
          "runs": [
            {
              "text": "PISPs",
              "bold": true
            },
            " should provide messaging to inform PSUs that they will be taken to their ASPSPs to complete the payment."
          ]
        },
        {
          "type": "p",
          "runs": [
            "Example wording: ‘",
            {
              "text": "We will securely transfer to YOUR ASPSP to authenticate and make the payment",
              "italic": true
            },
            "“."
          ]
        }
      ],
      "popup": [
        {
          "type": "p",
          "runs": [
            "PISPs should provide messaging to inform PSUs that they will be taken to their ASPSPs to complete the payment. Example wording: %22We will securely transfer to YOUR ASPSP to authenticate and make the payment“."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-5",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item5",
      "body": [
        {
          "type": "p",
          "runs": [
            "Generic PISP to ASPSP redirection screen and message. Please refer to sections ",
            {
              "text": "Browser based redirection – PIS",
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/redirection-browser-based-redirection-pis/latest/",
              "bold": true
            },
            ", ",
            {
              "text": "App based redirection – PIS",
              "bold": true,
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/redirection-app-based-redirection-pis/latest/"
            },
            " and ",
            {
              "text": "Effective use of redirection screens.",
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/redirection-section-b/latest/#Effective-use-redirection-screens",
              "bold": true
            }
          ]
        }
      ],
      "popup": [
        {
          "type": "p",
          "runs": [
            "Generic PISP to ASPSP redirection screen and message. Please refer to Sections Browser based redirection – PIS, App based redirection – PIS and Effective use of redirection screens."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-6",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item6",
      "body": [
        {
          "type": "p",
          "runs": [
            "ASPSPs ",
            {
              "text": "must",
              "bold": true
            },
            " display as minimum the Payment Amount, Currency and the Payee Account Name to make the PSU aware of these details (unless an SCA exemption is being applied). These details must be displayed as part of the authentication journey on ",
            {
              "text": "at least one ",
              "bold": true
            },
            "of the following screens without introducing additional confirmation screens (unless supplementary information is required, refer to section ",
            {
              "text": "Single Domestic Payments – Supplementary info.",
              "bold": true,
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-supplementary-information/latest/"
            }
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "ASPSPs’ Authentication screen (recommended)."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "ASPSP to PISP redirection screen"
          ]
        }
      ],
      "popup": [
        {
          "type": "p",
          "runs": [
            "ASPSPs must display as minimum the Payment Amount, Currency and the Payee Account Name to make the PSU aware of these details (unless an SCA exemption is being applied). These details must be displayed as part of the authentication journey on at least one of the following screens without introducing additional confirmation screens (unless supplementary information is required, refer to section Single Domestic Payments – Supplementary info. ASPSPs’ Authentication screen (recommended). ASPSP to PISP redirection screen These details must be displayed as part of the authentication journey on at least one of the following screens without introducing additional confirmation screens (unless supplementary information is required, refer to section 4.1.2)"
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-6a",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item6a",
      "body": [
        {
          "type": "p",
          "runs": [
            "ASPSPs ",
            {
              "text": "must",
              "bold": true
            },
            " offer the same minimum and maximum payment limits for payment types, as they offer in their direct online channels."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-7",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item7",
      "body": [
        {
          "type": "bullet",
          "runs": [
            "ASPSPs ",
            {
              "text": "should",
              "bold": true
            },
            " inform PSUs about their “point of no return” for making the payment and that their payment will be made after authentication occurs. Example wording: ‘Authenticate to make payment”."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "For recognition based biometrics (e.g. Face ID) which can be more immediate the biometric authentication ",
            {
              "text": "should",
              "bold": true
            },
            " be invoked after a delay or through a call to action to allow the PSU the ability to view the details."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "ASPSPs ",
            {
              "text": "could",
              "bold": true
            },
            " display the balance of PSUs payment account (not shown on the user journey) as part of the authentication journey on any of the following screens:"
          ]
        },
        {
          "type": "number",
          "runs": [
            "ASPSPs’ Authentication screen."
          ]
        },
        {
          "type": "number",
          "runs": [
            "ASPSP to PISP redirection screen."
          ]
        },
        {
          "type": "p",
          "runs": [
            "Displaying the balance in this instance need not require any additional strong customer authentication."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "ASPSPs ",
            {
              "text": "must",
              "bold": true
            },
            " ensure that they comply with their obligations relating to the FCA’s High Cost Credit Review: ",
            {
              "text": "Overdrafts consultation paper and policy statement (CP18/42)",
              "bold": true,
              "href": "https://standards.openbanking.org.uk/wp-content/uploads/2022/04/cp18-42.pdf"
            },
            {
              "text": ".",
              "bold": true
            }
          ]
        }
      ],
      "popup": [
        {
          "type": "p",
          "runs": [
            "ASPSPs should inform PSUs about their “point of no return” for making the payment and that their payment will be made after authentication occurs. Example wording: %22Authenticate to make payment”. For recognition based biometrics (e.g. Face ID) which can be more immediate the biometric authentication should be invoked after a delay or through a call to action to allow the PSU the ability to view the details. ASPSPs could display the balance of PSUs payment account (not shown on user journey) as part of the authentication journey on any of the following screens: 1. ASPSPs’ Authentication screen. 2. ASPSP to PISP redirection screen. Displaying the balance in this instance need not require any additional strong customer authentication."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-8",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item8",
      "body": [
        {
          "type": "p",
          "runs": [
            "SCA Authentication (including dynamic linking) ",
            {
              "text": "must",
              "bold": true
            },
            " be the only action required at the ASPSPs (unless supplementary information required, refer to section ",
            {
              "text": "Single Domestic Payments – Supplementary info.",
              "bold": true,
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-supplementary-information/latest/"
            },
            " The ASPSP authentication ",
            {
              "text": "must ",
              "bold": true
            },
            "have no more than the number of steps that the PSU would experience when directly accessing the ASPSP channel."
          ]
        }
      ],
      "popup": [
        {
          "type": "p",
          "runs": [
            "SCA Authentication (including dynamic linking) must be the only action required at the ASPSPs (unless supplementary information required, refer to section Single Domestic Payments – Supplementary info). The ASPSP authentication must have no more than the number of steps that the PSU would experience when directly accessing the ASPSP channel."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-9",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item9",
      "body": [
        {
          "type": "p",
          "runs": [
            "Generic ASPSP to PISP redirection screen and message. Please refer to section ",
            {
              "text": "Effective use of redirection screens",
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/redirection-section-b/latest/#Effective-use-redirection-screens",
              "bold": true
            },
            "."
          ]
        }
      ],
      "popup": [
        {
          "type": "p",
          "runs": [
            "Generic ASPSP to PISP redirection screen and message. Please refer to Section Effective use of redirection screens."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-10",
      "title": "PISP Confirmation",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item10",
      "body": [
        {
          "type": "p",
          "runs": [
            "PISPs ",
            {
              "text": "must",
              "bold": true
            },
            " display the information received from the ASPSP. This information may include:"
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "The unique identifier assigned to the payment instruction by ASPSPs."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "The payment status (and status update date & time) – Confirmation of successful payment initiation."
          ]
        },
        {
          "type": "p",
          "runs": [
            "If received by ASPSPs, PISPs must display any of the following information regarding initiation and execution of the payment:"
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "The expected payment execution date & time."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "The expected settlement date & time (i.e. the value date of the payment)."
          ]
        },
        {
          "type": "bullet",
          "runs": [
            "The ASPSP charges (where applicable)."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-11",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item11",
      "body": [
        {
          "type": "p",
          "runs": [
            "If PSUs provide their payment account identification details (as per item #2 options), the PISP could, with the consent of the PSU, save the account details for future transactions (such as making further payments or initiating refunds back to PSUs) where this is part of the payment initiation service explicitly requested by the PSU. For example, a merchant, upon request from the PSU, may initiate a refund back to the PSU, by instructing the same PISP that initiated the initial PSU transaction to use the saved PSU payment account identification details as the beneficiary details for the refund. This will be dependant on the same PISP being used by both the PSU and the merchant, their specific contractual terms and relevant regulatory obligations under GDPR/PSRs. Moreover, PISPs can use this consent to provide a hint of the PSU’s identity using the customer identifier as part of the payment request to enable the subsequent payment journey contemplated in section ",
            {
              "text": "Using an available exemption with a customer identifier",
              "bold": true,
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/rts-sca-exemptions-using-an-available-exemption-with-a-customer-identifier/latest/"
            },
            "."
          ]
        }
      ],
      "popup": [
        {
          "type": "p",
          "runs": [
            "If PSUs provide their payment account identification details (as per item #2 options), the PISP could, with the consent of the PSU, save the account details for future transactions (such as making further payments or initiating refunds back to PSUs) where this is part of the payment initiation service explicitly requested by the PSU. For example, a merchant, upon request from the PSU, may initiate a refund back to the PSU, by instructing the same PISP that initiated the initial PSU transaction to use the saved PSU payment account identification details as the beneficiary details for the refund. This will be dependant on the same PISP being used by both the PSU and the merchant, their specific contractual terms and relevant regulatory obligations under GDPR/PSRs. Moreover, PISPs can use this consent to provide a hint of the PSU’s identity using the customer identifier as part of the payment request to enable the subsequent payment journey contemplated in Using an available exemption with a customer identifier."
          ]
        }
      ]
    },
    {
      "id": "pisp-v4-0-1-item-12",
      "version": "v4.0.1",
      "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/#Item12",
      "body": [
        {
          "type": "p",
          "runs": [
            {
              "text": "Further Payment Status Update",
              "bold": true
            },
            " PISPs ",
            {
              "text": "should",
              "bold": true
            },
            " follow up with ASPSPs in order to check and update the PSUs with the most updated information that can be received by ASPSPs in relation to the execution of the payment. For more details on Payment Status, please also refer to section ",
            {
              "text": "Payment Status.",
              "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/appendices/info-flow-payment-status/latest/",
              "bold": true
            }
          ]
        }
      ]
    }
  ],
  "services": [
    {
      "id": "PIS",
      "label": "Payment Initiation Services",
      "journeys": [
        {
          "id": "account-selection-at-pisp",
          "label": "Account Selection at PISP",
          "variants": [
            {
              "id": "single-domestic-payment",
              "label": "Single Domestic Payment",
              "source": {
                "version": "v4.0.1",
                "url": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-acc-selection-pisp/latest/",
                "map": "https://standards.openbanking.org.uk/wp-content/uploads/2022/04/J-4.1.1.-Single-Domestic-Payments-Acc-Selection-PISP.png",
                "wireframe": "https://standards.openbanking.org.uk/wp-content/uploads/2022/04/Z-4.1.1.-Single-Domestic-Payments-Acc-Selection-PISP-3.png",
                "notes": [
                  "Observed 2026-12-31 15:23 UTC: /latest/ served version 4.0.1, published 18 Mar 2026 (WordPress page 17541). Recheck before publication.",
                  "Map PNG SHA-256 748bb43fccc312e3121df90797f43f9d718706b9b48041f42978bb02bd48dc91 (2146x895, Last-Modified 1 Apr 2026). Wireframe PNG SHA-256 0b2d1a3c03fe1141d080db99f27b179ffd2739ac875a020261da9af6d6068d53 (2146x1110, Last-Modified 1 Apr 2026). Workbook SHA-256 63dadf859e3a91b187b5b856f6a90dd97e9e23a27aee20ba71ffca8fbd10ab48.",
                  "Standards review: the payer sort code is 49-59-60 on the consent screen (Payer information) but 48-59-60 on the confirmation screen (Payment information). Both are preserved as printed.",
                  "Standards review: Payee Name reads MERCHANT on the first PISP screen and Merchant Ltd on the ASPSP screen. Both are preserved as printed.",
                  "Payment Total is printed as £ 31.94 (with a space) on both PISP screens before authentication and as £31.94 on the ASPSP and confirmation screens. Preserved as printed.",
                  "Standards review: item 12 is marked as a requirement (red, checklist 27) but its wording says should, and workbook row 27 is Recommended.",
                  "Standards review: item 7 is a CX consideration (turquoise) but its full text includes an ASPSPs must bullet on the FCA High Cost Credit Review (CP18/42). The hotspot pop-up omits that bullet.",
                  "Item 6a has no marker on the wireframe and no pop-up; it appears only in the checklist section (checklist 28f).",
                  "Item 8 lists checklist references 19 and 1 (printed 19 1); workbook rows 19 and 1 both exist.",
                  "The handoff arrows have no printed labels. Each handoff keeps a descriptive label from the wording of items 5, 6 and 9 (PISP to ASPSP redirection, ASPSP to PISP redirection) for reference, with showLabel false so it is not drawn on the arrow.",
                  "Both Back buttons have no documented destination and are kept without one.",
                  "The Save these payment details switch is drawn with a blue knob at the left on a light grey track. Recorded as off; confirm the intended state.",
                  "On the first two PISP screens the Payment Total row is drawn with a square grid icon and larger text. The icon is recorded as icon grid on both rows; the larger text is treated as styling.",
                  "On the consent screen the Payer information values are drawn about half a row below their labels; the pairing Sort Code 49-59-60, Account Number 72346879 is inferred from order.",
                  "The List of Saved Accounts dropdown shows no options in the source; options are left empty.",
                  "Hotspot pop-ups differ from the full text for items 2, 3, 4, 5, 6, 7, 8, 9, 11 and are kept separately; the full text is canonical. Pop-ups carry no links or emphasis. Item 2 pop-up: Open Banking V3, Note 1:, sort code, OBL standards (full text: Open Banking Standard V3, Note:, sortcode, Open Banking Standard). Item 3: item #1 and item #2 (full text: item 1, item 2). Items 4 and 7: a literal %22 where the full text has ‘. Items 5 and 9: Sections/Section (full text: sections/section). Item 6 repeats its second sentence, ending refer to section 4.1.2). Item 7: not shown on user journey (full text: on the user journey) and omits the CP18/42 must bullet. Item 8: Supplementary info) (full text: Supplementary info.). Item 11: contemplated in Using... (full text: contemplated in section Using...). Pop-ups 1, 10 and 12 match the full text apart from layout.",
                  "Full-text quotation marks are mismatched in the source (item 4 opens with ‘ and closes with “; item 7 opens with ‘ and closes with ”). Preserved as printed.",
                  "Bullets drawn with a • character in indented paragraphs (items 1, 3 and 10) are represented as bullet blocks; empty spacer paragraphs and empty list items are omitted. HTML whitespace is collapsed as rendered.",
                  "The introduction holds the three paragraphs between the User Journey map and the Wireframes heading. The closing holds the Note heading and payment schemes paragraph and the What the research says quote with its citation link. The page's block-quote styling is represented as ordinary paragraphs.",
                  "Standards review: the summary banner above the map is a shorter variant of the second introduction paragraph (once authenticated, without including the PSUs’ account details). Only the introduction paragraphs are included.",
                  "Standards review: the payment schemes paragraph ends with a separate full-stop link to …/single-domestic-payments-supplementary-information/v4-0-1-draft1#SIP-BACS-CHAPS (redirected to /latest/ on 31 Dec 2026). Preserved as printed.",
                  "Standards review: the research quote reads 64% of customersprefer (missing space) and ends with a non-breaking space. Preserved as printed apart from the trailing space.",
                  "Account Selection at ASPSP item 12 (checklist 25 26) states PISP Confirmation: As per Single Domestic Payments – a/c selection @ PISP, item 10. It is a shared-wording test case only; no ASPSP journey is included."
                ]
              },
              "workbooks": [
                {
                  "label": "CEG Checklist Reference",
                  "url": "https://standards.openbanking.org.uk/wp-content/uploads/2024/06/Customer-Experience-Guidelines-Checklist-Version-v4.0-Final.xlsx"
                }
              ],
              "introduction": [
                {
                  "type": "p",
                  "runs": [
                    "PSUs can initiate, by providing their consent to PISPs, an instruction to their ASPSPs to make a one-off payment for a specific amount to a specific payee."
                  ]
                },
                {
                  "type": "p",
                  "runs": [
                    "Where all information for a complete payment order (including the PSUs’ account details) is passed from PISPs to ASPSPs, once PSUs have been authenticated, PSUs must be directed back to the PISP domain without any further steps taking place in the ASPSP domain."
                  ]
                },
                {
                  "type": "p",
                  "runs": [
                    "This excludes the cases where supplementary information is required to be provided to PSUs as described in section ",
                    {
                      "text": "Single Domestic Payments – Supplementary info.",
                      "bold": true,
                      "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-supplementary-information/latest/"
                    }
                  ]
                }
              ],
              "stations": [
                {
                  "id": "enter-account-details",
                  "label": "Enter Account Details",
                  "party": "PISP"
                },
                {
                  "id": "payment-information-summary-confirm",
                  "label": "Payment Information Summary & Confirm",
                  "party": "PISP"
                },
                {
                  "id": "authentication",
                  "label": "Authentication",
                  "party": "ASPSP",
                  "lock": true
                },
                {
                  "id": "payment-initiation-successful",
                  "label": "Payment Initiation Successful",
                  "party": "PISP"
                }
              ],
              "screens": [
                {
                  "id": "pisp-enter-account-details",
                  "station": "enter-account-details",
                  "label": "PISP",
                  "progress": {
                    "steps": [
                      "Consent",
                      "Authenticate",
                      "Complete"
                    ],
                    "current": 1
                  },
                  "groups": [
                    {
                      "id": "s1-payment-summary",
                      "style": "summary",
                      "items": [
                        {
                          "id": "s1-payment-total",
                          "type": "field",
                          "label": "Payment Total",
                          "value": "£ 31.94",
                          "icon": "grid"
                        },
                        {
                          "id": "s1-payee-name",
                          "type": "field",
                          "label": "Payee Name",
                          "value": "MERCHANT"
                        },
                        {
                          "id": "s1-sort-code",
                          "type": "field",
                          "label": "Sort Code",
                          "value": "20-40-60"
                        },
                        {
                          "id": "s1-account-number",
                          "type": "field",
                          "label": "Account Number",
                          "value": "98765432"
                        },
                        {
                          "id": "s1-payment-reference",
                          "type": "field",
                          "label": "Payment Reference",
                          "value": "Merchant Ltd"
                        }
                      ]
                    },
                    {
                      "id": "s1-payment-method",
                      "label": "Select payment method",
                      "style": "plain",
                      "items": [
                        {
                          "id": "s1-credit-debit-card",
                          "type": "context",
                          "label": "Credit/Debit Card"
                        },
                        {
                          "id": "s1-paypal",
                          "type": "context",
                          "label": "PayPal"
                        }
                      ]
                    },
                    {
                      "id": "s1-pay-by-bank-account",
                      "label": "Pay by bank account",
                      "style": "disclosure",
                      "expanded": true,
                      "items": [
                        {
                          "id": "s1-select-your-account",
                          "type": "radio",
                          "label": "Select your Account",
                          "set": "s1-payer-account",
                          "checked": true
                        },
                        {
                          "id": "s1-saved-accounts",
                          "type": "select",
                          "label": "List of Saved Accounts",
                          "options": []
                        },
                        {
                          "id": "s1-add-new-bank-details",
                          "type": "radio",
                          "label": "Add new Bank Details",
                          "set": "s1-payer-account",
                          "checked": false
                        },
                        {
                          "id": "s1-select-bank",
                          "type": "radio",
                          "label": "Select your Bank or Building Society",
                          "set": "s1-payer-account",
                          "checked": false
                        }
                      ]
                    },
                    {
                      "id": "s1-actions",
                      "style": "actions",
                      "items": [
                        {
                          "id": "s1-back",
                          "type": "back",
                          "label": "Back"
                        },
                        {
                          "id": "s1-proceed",
                          "type": "button",
                          "label": "Proceed",
                          "to": "pisp-consent"
                        }
                      ]
                    }
                  ]
                },
                {
                  "id": "pisp-consent",
                  "station": "payment-information-summary-confirm",
                  "label": "PISP",
                  "progress": {
                    "steps": [
                      "Consent",
                      "Authenticate",
                      "Complete"
                    ],
                    "current": 1
                  },
                  "groups": [
                    {
                      "id": "s2-permission",
                      "style": "plain",
                      "items": [
                        {
                          "id": "s2-heading",
                          "type": "heading",
                          "label": "Permission to make a payment"
                        },
                        {
                          "id": "s2-permission-text",
                          "type": "text",
                          "label": "We need your permission to securely initiate payment order from your bank or building society account."
                        }
                      ]
                    },
                    {
                      "id": "s2-payment-summary",
                      "style": "summary",
                      "items": [
                        {
                          "id": "s2-payment-total",
                          "type": "field",
                          "label": "Payment Total",
                          "value": "£ 31.94",
                          "icon": "grid"
                        },
                        {
                          "id": "s2-payment-reference",
                          "type": "field",
                          "label": "Payment Reference",
                          "value": "Merchant Ltd"
                        },
                        {
                          "id": "s2-payment-date",
                          "type": "field",
                          "label": "Payment Date",
                          "value": "18/11/2020"
                        }
                      ]
                    },
                    {
                      "id": "s2-payee-information",
                      "label": "Payee information",
                      "style": "disclosure",
                      "expanded": true,
                      "items": [
                        {
                          "id": "s2-payee-bank",
                          "type": "text",
                          "label": "MERCHANT ASPSP"
                        },
                        {
                          "id": "s2-payee-sort-code",
                          "type": "field",
                          "label": "Sort Code",
                          "value": "20-40-60"
                        },
                        {
                          "id": "s2-payee-account-number",
                          "type": "field",
                          "label": "Account Number",
                          "value": "98765432"
                        }
                      ]
                    },
                    {
                      "id": "s2-payer-information",
                      "label": "Payer information",
                      "style": "disclosure",
                      "expanded": true,
                      "items": [
                        {
                          "id": "s2-payer-bank",
                          "type": "text",
                          "label": "YOUR ASPSP"
                        },
                        {
                          "id": "s2-payer-sort-code",
                          "type": "field",
                          "label": "Sort Code",
                          "value": "49-59-60"
                        },
                        {
                          "id": "s2-payer-account-number",
                          "type": "field",
                          "label": "Account Number",
                          "value": "72346879"
                        }
                      ]
                    },
                    {
                      "id": "s2-terms",
                      "label": "Terms",
                      "style": "disclosure",
                      "expanded": false,
                      "items": []
                    },
                    {
                      "id": "s2-transfer",
                      "style": "plain",
                      "items": [
                        {
                          "id": "s2-transfer-message",
                          "type": "text",
                          "label": "We will securely transfer to YOUR ASPSP to authenticate and make the payment"
                        }
                      ]
                    },
                    {
                      "id": "s2-actions",
                      "style": "actions",
                      "items": [
                        {
                          "id": "s2-back",
                          "type": "back",
                          "label": "Back"
                        },
                        {
                          "id": "s2-allow",
                          "type": "button",
                          "label": "I Allow",
                          "to": "aspsp-authentication"
                        }
                      ]
                    }
                  ]
                },
                {
                  "id": "aspsp-authentication",
                  "station": "authentication",
                  "label": "YOUR ASPSP",
                  "groups": [
                    {
                      "id": "s3-payment-summary",
                      "style": "summary",
                      "items": [
                        {
                          "id": "s3-payment-total",
                          "type": "field",
                          "label": "Payment Total",
                          "value": "£31.94"
                        },
                        {
                          "id": "s3-payee-name",
                          "type": "field",
                          "label": "Payee Name",
                          "value": "Merchant Ltd"
                        }
                      ]
                    },
                    {
                      "id": "s3-authenticate",
                      "style": "plain",
                      "items": [
                        {
                          "id": "s3-fingerprint",
                          "type": "fingerprint",
                          "label": "Authenticate to make payment",
                          "to": "pisp-confirmation"
                        }
                      ]
                    }
                  ]
                },
                {
                  "id": "pisp-confirmation",
                  "station": "payment-initiation-successful",
                  "label": "PISP",
                  "progress": {
                    "steps": [
                      "Consent",
                      "Authenticate",
                      "Complete"
                    ],
                    "current": 3
                  },
                  "groups": [
                    {
                      "id": "s4-outcome",
                      "style": "plain",
                      "items": [
                        {
                          "id": "s4-thank-you",
                          "type": "success",
                          "label": "Thank you"
                        },
                        {
                          "id": "s4-submitted",
                          "type": "text",
                          "label": "Your payment order has been submitted"
                        }
                      ]
                    },
                    {
                      "id": "s4-transaction-summary",
                      "style": "summary",
                      "items": [
                        {
                          "id": "s4-transaction-id",
                          "type": "field",
                          "label": "Transaction ID",
                          "value": "0-9328-472398"
                        },
                        {
                          "id": "s4-payment-date",
                          "type": "field",
                          "label": "Payment Date",
                          "value": "18/11/2020"
                        },
                        {
                          "id": "s4-total-paid",
                          "type": "field",
                          "label": "Total Paid",
                          "value": "£31.94"
                        }
                      ]
                    },
                    {
                      "id": "s4-payment-information",
                      "label": "Payment information",
                      "style": "summary",
                      "items": [
                        {
                          "id": "s4-bank-name",
                          "type": "field",
                          "label": "Bank Name",
                          "value": "YOUR ASPSP"
                        },
                        {
                          "id": "s4-sort-code",
                          "type": "field",
                          "label": "Sort Code",
                          "value": "48-59-60"
                        },
                        {
                          "id": "s4-account-number",
                          "type": "field",
                          "label": "Account Number",
                          "value": "72346879"
                        },
                        {
                          "id": "s4-payment-reference",
                          "type": "field",
                          "label": "Payment Reference",
                          "value": "Merchant Ltd"
                        }
                      ]
                    },
                    {
                      "id": "s4-save",
                      "style": "plain",
                      "items": [
                        {
                          "id": "s4-save-details",
                          "type": "switch",
                          "label": "Save these payment details for future transactions and refunds?",
                          "checked": false
                        }
                      ]
                    },
                    {
                      "id": "s4-actions",
                      "style": "actions",
                      "items": [
                        {
                          "id": "s4-finish",
                          "type": "button",
                          "label": "Finish",
                          "finish": true
                        }
                      ]
                    }
                  ]
                }
              ],
              "transitions": [
                {
                  "id": "pisp-to-aspsp",
                  "from": "pisp-consent",
                  "to": "aspsp-authentication",
                  "label": "PISP to ASPSP redirection",
                  "showLabel": false
                },
                {
                  "id": "aspsp-to-pisp",
                  "from": "aspsp-authentication",
                  "to": "pisp-confirmation",
                  "label": "ASPSP to PISP redirection",
                  "showLabel": false
                }
              ],
              "occurrences": [
                {
                  "id": "item-1",
                  "number": "1",
                  "kind": "requirement",
                  "master": "pisp-v4-0-1-item-1",
                  "checklist": [
                    "22"
                  ],
                  "anchor": "s1-payment-summary",
                  "side": "left"
                },
                {
                  "id": "item-2",
                  "number": "2",
                  "kind": "requirement",
                  "master": "pisp-v4-0-1-item-2",
                  "checklist": [
                    "24"
                  ],
                  "anchor": "s1-select-your-account",
                  "side": "left"
                },
                {
                  "id": "item-3",
                  "number": "3",
                  "kind": "requirement",
                  "master": "pisp-v4-0-1-item-3",
                  "checklist": [
                    "8"
                  ],
                  "anchor": "pisp-consent",
                  "side": "left"
                },
                {
                  "id": "item-4",
                  "number": "4",
                  "kind": "cx",
                  "master": "pisp-v4-0-1-item-4",
                  "checklist": [],
                  "anchor": "s2-transfer-message",
                  "side": "left"
                },
                {
                  "id": "item-5",
                  "number": "5",
                  "kind": "cx",
                  "master": "pisp-v4-0-1-item-5",
                  "checklist": [],
                  "anchor": "pisp-to-aspsp"
                },
                {
                  "id": "item-6",
                  "number": "6",
                  "kind": "requirement",
                  "master": "pisp-v4-0-1-item-6",
                  "checklist": [
                    "28"
                  ],
                  "anchor": "aspsp-authentication",
                  "side": "right"
                },
                {
                  "id": "item-6a",
                  "number": "6a",
                  "kind": "requirement",
                  "master": "pisp-v4-0-1-item-6a",
                  "checklist": [
                    "28f"
                  ]
                },
                {
                  "id": "item-7",
                  "number": "7",
                  "kind": "cx",
                  "master": "pisp-v4-0-1-item-7",
                  "checklist": [],
                  "anchor": "s3-payment-summary",
                  "side": "right"
                },
                {
                  "id": "item-8",
                  "number": "8",
                  "kind": "requirement",
                  "master": "pisp-v4-0-1-item-8",
                  "checklist": [
                    "19",
                    "1"
                  ],
                  "anchor": "s3-fingerprint",
                  "side": "left"
                },
                {
                  "id": "item-9",
                  "number": "9",
                  "kind": "cx",
                  "master": "pisp-v4-0-1-item-9",
                  "checklist": [],
                  "anchor": "aspsp-to-pisp"
                },
                {
                  "id": "item-10",
                  "number": "10",
                  "kind": "requirement",
                  "master": "pisp-v4-0-1-item-10",
                  "checklist": [
                    "25",
                    "26"
                  ],
                  "anchor": "s4-transaction-summary",
                  "side": "left"
                },
                {
                  "id": "item-11",
                  "number": "11",
                  "kind": "cx",
                  "master": "pisp-v4-0-1-item-11",
                  "checklist": [],
                  "anchor": "s4-save-details",
                  "side": "right"
                },
                {
                  "id": "item-12",
                  "number": "12",
                  "kind": "requirement",
                  "master": "pisp-v4-0-1-item-12",
                  "checklist": [
                    "27"
                  ],
                  "anchor": "pisp-confirmation",
                  "side": "right"
                }
              ],
              "closing": [
                {
                  "type": "heading",
                  "runs": [
                    "Note"
                  ]
                },
                {
                  "type": "p",
                  "runs": [
                    "This core journey will result in a single domestic payment which will be processed by the ASPSPs as a Single Immediate Payment (SIP) via Faster Payments. Single domestic payments through other payment schemes can be initiated as described in section ",
                    {
                      "text": "Single Domestic Payments – BACS and CHAPS",
                      "bold": true,
                      "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-supplementary-information/latest/#SIP-BACS-CHAPS"
                    },
                    {
                      "text": ".",
                      "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/payment-initiation-services/single-domestic-payments-supplementary-information/v4-0-1-draft1#SIP-BACS-CHAPS"
                    }
                  ]
                },
                {
                  "type": "p",
                  "runs": [
                    {
                      "text": "What the research says",
                      "bold": true
                    }
                  ]
                },
                {
                  "type": "p",
                  "runs": [
                    "“Consumer research has shown that 64% of customersprefer to be shown confirmation that the payment has been received at the TPP. This would provide reassurance that the process has worked.”"
                  ]
                },
                {
                  "type": "p",
                  "runs": [
                    {
                      "text": "Click for customer research",
                      "href": "https://standards.openbanking.org.uk/customer-experience-guidelines/appendices/cx-guidelines-consultation-research-data/latest/"
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```
