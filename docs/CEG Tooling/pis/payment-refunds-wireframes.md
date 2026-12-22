---
title: 'Wireframes: Payment Refunds'
excerpt: >-
  Configure checkout consent, bank account selection and confirmation for refund
  routing details.
hidden: true
---
Simulate refund-details permission at checkout and compare what the payment provider receives with and without it. This journey does not collect real account details, submit a payment or issue a refund.

## Journey

| Setting | Value |
| --- | --- |
| Journey name | Payment Refunds |
| Service | PIS |
| Guidance page | payment-refunds |
| Start screen | Review payment |
| TPP role | PISP |
| TPP name | Lumen Payments |
| ASPSP name | Global Bank |

## Stages

| Stage | Party |
| --- | --- |
| Give consent | PISP |
| Authenticate and select account | ASPSP |
| Show payment status | PISP |

## Options

| Option | Choice | Default | Description |
| --- | --- | --- | --- |
| Scenario | Refund possible | Yes | Checkout lets the customer grant or decline permission to request refund details. |
| Scenario | Refund not realistically possible | | Checkout does not ask for permission to request refund details. |

## Screen: Review payment

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Give consent |
| Back allowed | No |

| Element | Text | Roundel | Goes to | Show when |
| --- | --- | --- | --- | --- |
| Title | Review your payment | | | |
| Data row | Amount — GBP 48.00 | | | |
| Data row | Payee — Example Supplies | | | |
| Data row | Payment reference — ORDER-1042 | | | |
| Text | You’ll choose the account to pay from at [ASPSP]. | | | |
| Text | If you give permission, we’ll ask [ASPSP] for the sort code and account number of the account you pay from. | 1 | | Scenario is Refund possible |
| Text | If you request a refund later, we may use these details or share them with Example Supplies so the refund can be sent to that account. | 2 | | Scenario is Refund possible |
| Button | Agree to pay and allow the refund-details request | | Redirect with permission | Scenario is Refund possible |
| Button | Agree to pay without allowing the refund-details request | | Redirect without permission | Scenario is Refund possible |
| Button | Agree to pay and go to [ASPSP] | | Redirect without permission | Scenario is Refund not realistically possible |

## Screen: Redirect with permission

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate and select account |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | | |
| Button | Continue to simulate the redirect | | Authenticate with permission |

## Screen: Redirect without permission

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Authenticate and select account |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Taking you to [ASPSP] | | |
| Button | Continue to simulate the redirect | | Authenticate without permission |

## Screen: Authenticate with permission

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and select account |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate with [ASPSP] | | |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | | |
| Button | Authenticate | | Pay with permission |

## Screen: Authenticate without permission

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and select account |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Authenticate with [ASPSP] | | |
| Biometric | Simulated strong customer authentication. Do not enter real credentials. | | |
| Button | Authenticate | | Pay without permission |

## Screen: Pay with permission

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and select account |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose the account to pay from | | |
| Data row | Payment — GBP 48.00 to Example Supplies | | |
| Account list | [ASPSP] current account — ending 1234 | | |
| Button | Confirm payment | | Return with refund details |

## Screen: Pay without permission

| Setting | Value |
| --- | --- |
| Party | ASPSP |
| Stage | Authenticate and select account |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Choose the account to pay from | | |
| Data row | Payment — GBP 48.00 to Example Supplies | | |
| Account list | [ASPSP] current account — ending 1234 | | |
| Button | Confirm payment | | Return without refund details |

## Screen: Return with refund details

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | | |
| Text | In this simulation, the payment initiation response includes the routing details of the account debited, because refund permission was granted. | 3 | |
| Button | Continue to simulate the return | | Refund details received |

## Screen: Return without refund details

| Setting | Value |
| --- | --- |
| Party | Redirect |
| Stage | Show payment status |
| Source | Illustrative variation |
| Back allowed | No |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Returning you to [TPP name] | | |
| Button | Continue to simulate the return | | Payment submitted without refund details |

## Screen: Refund details received

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Outcome | Success |
| Outcome summary | The sample original payment was submitted and the PISP received refund routing details. No refund was issued. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Original payment submitted | | |
| Data row | Payment reference — ORDER-1042 | | |
| Text | We received the routing details for the account you paid from (ending 1234) so they can be used if you request a refund. | 4 | |
| Text | We keep the details securely and only as long as needed for the refund purpose. | 5 | |
| Data row | Refund status — No refund issued | | |
| Button | Start again | | Restart |

## Screen: Payment submitted without refund details

| Setting | Value |
| --- | --- |
| Party | PISP |
| Stage | Show payment status |
| Outcome | Success |
| Outcome summary | The sample original payment was submitted without requesting or receiving refund routing details. |

| Element | Text | Roundel | Goes to |
| --- | --- | --- | --- |
| Title | Original payment submitted | | |
| Data row | Payment reference — ORDER-1042 | | |
| Text | We did not request or receive routing details for refunds through this checkout. | | |
| Data row | Refund status — No refund issued | | |
| Button | Start again | | Restart |