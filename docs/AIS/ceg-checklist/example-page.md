---
title: Example Page
deprecated: false
hidden: false
metadata:
  robots: index
---
## Example page: "AIS — Connect a bank"

### Journey details

| Setting   | Value   |
| --------- | ------- |
| Family    | AIS     |
| Starts at | Welcome |

### Step: Welcome

| Setting     | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shown by    | Lumen                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Screen type | Information                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Guidance    | **Your money, in one place**<br /><br />See your balances and spending together, without switching between banking apps.<br /><br />**Read only** - No payment permission<br />**Your Choice** - Pick accounts at your bank<br /><br />**You stay in control**<br />You decide which accounts to share.  You can disconnect Open Banking connected accounts whenever you want.<br /><br />**Who provides the service?**<br />**Lumen is a fictional account information provider.  All names and data in this demo are examples.**<br /><br />**How is this secure?**<br />This is only a simulation. In a live journey, your bank authenticates you using its usual methods and does not share your login credentials with the provider. |
| Button      | Continue → Choose your bank                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

See your balances and spending together, without switching between banking apps.

### Step: Choose your bank

| Setting     | Value                                                                                                                                           |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Shown by    | Lumen                                                                                                                                           |
| Screen type | Form                                                                                                                                            |
| Guidance    | **Choose your bank**<br />We will build the data request around the information your bank supports. <span style={{ color: "#c62828" }}>❶</span> |
| Button      | Continue → Share your account information                                                                                                       |
| Guidance links | [Identify the bank before requesting consent](doc:example-page#identify-the-bank-before-requesting-consent) |

### Step: Share your account information

<Table>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Value
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Shown by
      </td>

      <td>
        Lumen
      </td>
    </tr>

    <tr>
      <td>
        Screen type
      </td>

      <td>
        Information
      </td>
    </tr>

    <tr>
      <td>
        Guidance
      </td>

      <td>
        **Share your account information**<br />You are giving permission to Lumen, not granting permission to make payments.<span style={{ color: "#c62828" }}>❷</span><br /><br />**Why share?**<br />To provide a personal finance service, we analyse your income and spending. You get a consolidated view and, if you choose, a regular bills forecast.<br />

        **What will be shared?** <span style={{ color: "#c62828" }}>❸</span><br />Your Account Details - Identify your accounts and show your available balances.

        - Your account name, number and sort-code
        - Your account balance

        Your Account Transactions- Understand income and spending over the last 90 days.

        - Details of your transactions

        <br />Your Regular Payments (optional) - Add upcoming regular payments to your budget forecast.

        - Your Standing Orders
        - Your Direct Debits

        Include regular payments - Turn off to use spending analysis without a bills forecast.<br /><br />For how long?

        - Bank    \[Bank Name]
        - Transaction history    Previous 90 days
        - Access    Ongoing until disconnected
        - Reconfirm with Lumen    At least every 90 days <span style={{ color: "#40E0D0" }}>❹</span><br /><br />**Who else sees the data?**<br /><br />No onward sharing is included in this account-sharing request. Optional partner insights are a separate example in Connections & lifecycle. Read the fictional privacy notice below.

        **Example privacy notice**<br />
        Lumen uses the account information to deliver the requested service under the example service contract. No advertising sale or onward sharing is part of this journey. Live providers must establish their actual processing basis, recipients, retention and customer rights.
      </td>
    </tr>

    <tr>
      <td>
        Button
      </td>

      <td>
        Allow data sharing → Continue to bank
      </td>
    </tr>

    <tr>
      <td>
        Guidance links
      </td>

      <td>
        [Explain consent and identify the provider](doc:example-page#explain-consent-and-identify-the-provider)<br />[Describe the data being requested](doc:example-page#describe-the-data-being-requested)
      </td>
    </tr>
  </tbody>
</Table>

<span style={{ color: "#40E0D0" }}>❹</span> CX Consideration.  The AISP **should** make the PSU aware that every 90 days the PSU need to reconfirm their consent to the AISP to use the service. The AISP should also inform the PSU that they no longer are required to re-authenticate with their bank unless there are exceptional circumstances.

### Step: Continue to bank

<Table>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Value
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Shown by
      </td>

      <td>
        Lumen
      </td>
    </tr>

    <tr>
      <td>
        Screen type
      </td>

      <td>
        Information
      </td>
    </tr>

    <tr>
      <td>
        Guidance
      </td>

      <td>
        **Continue to \[Bank Name]**<br />You are leaving Lumen to authenticate in your bank's app. <span style={{ color: "#40E0D0" }}>❺</span>

        **What happens next?**

        1. Authenticate using your usual bank method.

        2. Select the account(s) there.

        3. Return to Lumen for the result.

        Note: No real redirection takes place. Use the button below to simulate the hand-off at your own pace.
      </td>
    </tr>

    <tr>
      <td>
        Button
      </td>

      <td>
        Continue to \[Bank Name] → Sign in to your bank
      </td>
    </tr>
  </tbody>
</Table>

<span style={{ color: "#40E0D0" }}>❺</span> AISP should make the PSU aware on the inbound redirection screen that they will be taken to their ASPSP for authentication for account access.

### Step: Sign in to your bank

<Table>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Value
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Shown by
      </td>

      <td>
        Lumen
      </td>
    </tr>

    <tr>
      <td>
        Screen type
      </td>

      <td>
        Information
      </td>
    </tr>

    <tr>
      <td>
        Guidance
      </td>

      <td>
        **Sign in to your bank**
        Lumen is requesting access. Sign in using your normal bank method.

        **Your bank's authentication**<br /><br />\[Bank Name] app: the customer's usual biometric or other supported SCA method.

        Authentication is simulated by a button. No password, passcode, device factor or biometric is collected.

        The bank does not ask you to consent to AIS again. After sign-in, choose the accounts to share.
      </td>
    </tr>

    <tr>
      <td>
        Button
      </td>

      <td>
        Simulate bank authentication → Birch Bank accounts
      </td>
    </tr>

    <tr>
      <td>Cancel button</td>
      <td>Cancel request</td>
    </tr>

    <tr>
      <td>Cancel goes to</td>
      <td>Request cancelled</td>
    </tr>
  </tbody>
</Table>

### Step: Birch Bank accounts

<Table>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Value
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Shown by
      </td>

      <td>
        \[Bank Name]
      </td>
    </tr>

    <tr>
      <td>
        Screen type
      </td>

      <td>
        Form
      </td>
    </tr>

    <tr>
      <td>
        Guidance
      </td>

      <td>
        **Choose accounts to share**<br />Select the accounts Lumen will be able to access. This is account selection, not a second consent request. <span style={{ color: "#40E0D0" }}>❻</span>

        Joint-account data can include information about other account holders. This example assumes your bank profile permits sharing. <span style={{ color: "#c62828" }}>❼</span><br /><br />**View requested data (optional)**<br />- Your Account Details<br />- Your Account Transactions<br />- Your Regular Payments (optional)
      </td>
    </tr>

    <tr>
      <td>
        Behind the screen
      </td>

      <td>
        <span style={{ color: "#c62828" }}>❼</span> If the ASPSP provides an option for the PSU to view the data they have consented to share with the AISP as supplementary information, this must be done using the structure and language recommended by OBL following customer research (see Data Cluster Structure & Language below). Display of such information must not be provided to the PSU as a default.
      </td>
    </tr>

    <tr>
      <td>
        Button
      </td>

      <td>
        Continue with selected accounts → Redirect from bank
      </td>
    </tr>
  </tbody>
</Table>

<span style={{ color: "#40E0D0" }}>❻</span> ASPSPs must display the TPPs’ trading name/brand name (i.e. the Client Name in the software statement) to the PSU during authentication screens and on any Access Dashboards. They do not need to display the registered company name of the TPP even if it is different.

If there is an Agent acting on behalf of the TPP, ASPSPs must also display the Agent company name (as captured in the ‘On behalf of’ field of the software statement) to the PSU. (Please note that ASPSPs can only show the Agency/On Behalf field only in cases where this information has been provided by AISPs).

For examples of what names should be displayed, please refer to AIS Access Dashboard – Revocation (Examples).

### Step: Meadow Bank accounts

| Setting           | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Shown by          | Meadow Bank                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Screen type       | Form                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Guidance          | **Choose accounts to share**<br />Select the accounts Lumen will be able to access. This is account selection, not a second consent request.<span style={{ color: "#40E0D0" }}>❻</span><br /><br />Joint-account data can include information about other account holders. This example assumes your bank profile permits sharing. <span style={{ color: "#c62828" }}>❼</span><br /><br />**View requested data (optional)**<br />\- Your Account Details<br />\- Your Account Transactions<br />\- Your Regular Payments (optional) |
| Behind the screen | `<span style={{ color: "#c62828" }}>❼</span>` If the ASPSP provides an option for the PSU to view the data they have consented to share with the AISP as supplementary information, this must be done using the structure and language recommended by OBL following customer research (see Data Cluster Structure & Language below). Display of such information must not be provided to the PSU as a default.                                                                                                                       |
| Button            | Continue with selected accounts → Redirect from bank                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

<span style={{ color: "#40E0D0" }}>❻</span> ASPSPs must display the TPPs’ trading name/brand name (i.e. the Client Name in the software statement) to the PSU during authentication screens and on any Access Dashboards. They do not need to display the registered company name of the TPP even if it is different.

If there is an Agent acting on behalf of the TPP, ASPSPs must also display the Agent company name (as captured in the ‘On behalf of’ field of the software statement) to the PSU. (Please note that ASPSPs can only show the Agency/On Behalf field only in cases where this information has been provided by AISPs).

For examples of what names should be displayed, please refer to AIS Access Dashboard – Revocation (Examples).

### Step: Redirect from bank

<Table>
  <thead>
    <tr>
      <th>
        Setting
      </th>

      <th>
        Value
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Shown by
      </td>

      <td>
        \[Bank Name]
      </td>
    </tr>

    <tr>
      <td>
        Screen type
      </td>

      <td>
        Information
      </td>
    </tr>

    <tr>
      <td>
        Guidance
      </td>

      <td>
        **Returning to Lumen**<br />Your session with \[Bank Name] is closed.

        **Stay informed**<br />The provider will display the actual result of your request, not assume completion from the redirect alone.
      </td>
    </tr>

    <tr>
      <td>
        Button
      </td>

      <td>
        Return to Lumen → Accounts connected
      </td>
    </tr>
  </tbody>
</Table>

### Step: Accounts connected

| Setting | Value |
| --- | --- |
| Shown by | Lumen |
| Screen type | Result |
| Guidance | **Accounts connected**<br />Bank     \[Bank Name]<br />Accounts    \[Accounts to share at Birch Bank]<br />Access    Ongoing until disconnected<br />Reconfirm at Lumen by    7 Feb 2027<br /><br />Find and disconnect accounts in Lumen's Open Banking connected accounts. A new bank login is not automatically required every 90 days. |
| Button | Restart journey |

### Step: Meadow Bank result

| Setting | Value |
| --- | --- |
| Shown by | Lumen |
| Screen type | Result |
| Guidance | **Accounts connected**<br />Bank     \[Bank Name]<br />Accounts    \[Accounts to share at Meadow Bank]<br />Access    Ongoing until disconnected<br />Reconfirm at Lumen by    7 Feb 2027<br /><br />Find and disconnect accounts in Lumen's Open Banking connected accounts. A new bank login is not automatically required every 90 days. |
| Button | Restart journey |

### Step: Bank unavailable

| Setting | Value |
| --- | --- |
| Shown by | Lumen |
| Screen type | Problem |
| Guidance | **Bank unavailable**<br />Lumen couldn’t continue with \[Bank Name]. No accounts were connected. |
| Button | Restart journey |

### Step: Request cancelled

| Setting | Value |
| --- | --- |
| Shown by | Lumen |
| Screen type | Problem |
| Guidance | **Request cancelled**<br />You cancelled the request at your bank. No accounts were connected or shared with Lumen. |
| Button | Restart journey |

<br />

### Questions

| Step | Question | Answer type | Options | Required? | Error message |
| --- | --- | --- | --- | --- | --- |
| Choose your bank | Choose your bank | Choice | Birch Bank, Meadow Bank | Yes | Choose a bank to continue. |
| Birch Bank accounts | Accounts to share at Birch Bank | Choices | Current Account /xxxx1066 — Balance £271.04, Savings Account /xxxx2012 — Balance £836.50 | Yes | Choose one or more accounts to continue. |
| Meadow Bank accounts | Accounts to share at Meadow Bank | Choices | Current Account /xxxx1939 — Balance £1925.09, Instant Savings Account /xxxx1485 — Balance £5200.00 | Yes | Choose one or more accounts to continue. |

### Branches

| Step | If | Then go to |
| --- | --- | --- |
| Choose your bank | Scenario is "Bank unavailable" | Bank unavailable |
| Sign in to your bank | Choose your bank is Birch Bank | Birch Bank accounts |
| Sign in to your bank | Choose your bank is Meadow Bank | Meadow Bank accounts |
| Redirect from bank | Choose your bank is Meadow Bank | Meadow Bank result |

### How it works for authors

Ordinary text becomes the text on the phone screen.
Guidance links point to the relevant section of your CEG guidance pages. The annotation text is taken from those pages, so it is written in one place only.
Screen types and answer types come from a short, documented list, such as Information, Form, Consent, Bank sign-in and Result.
Branches use plain-language conditions, such as "Scenario is…" or "Amount is more than…".

### Catching mistakes

Each problem gets a plain-English message, for example:

Step "Choose your bank": the button goes to "Choose what to shar", but no step has that name.

These messages appear in place of the simulator and in a short list of all errors, so authors can fix them before publishing.

### Trade-offs

Authors have to keep the headings and table columns exactly as the template shows. Free-form edits elsewhere are fine.
A new kind of screen or interaction still needs a code change. New journeys built from existing screen types do not.

If this looks right, I'll write a short author guide and template. I'd then convert one existing journey, such as AIS "Connect a bank", to test the approach end to end.

## Identify the bank before requesting consent

| Setting | Value |
| --- | --- |
| Level | Required |

AISPs **must** ask the PSU to identify their ASPSP before requesting consent, so that the consent request can be constructed in line with the ASPSP's data capabilities (which the ASPSP **must** make available to all TPPs). ASPSP implementation guides, which are located on the Open Banking Developer Zone, will have information about the ASPSP's data capabilities.

## ❷ Explain consent and identify the provider

| Setting | Value |
| --- | --- |
| Level | Required |

AISPs **must** provide PSUs with sufficient information to enable PSUs to make an informed decision, for example, detail the purpose for which the data will be used (including whether any other parties will have access to the information) the period over which it has been requested and when the consent for the account information will expire (consent could be on-going or one-off).

AISPs **must** display the company’s trading name/brand name (i.e. the Client Name) to the PSU during the setup and revocation of consent. If the AISP is only trading with its registered company name then it **must** display that name to the PSU.

If the AISP is not the customer-facing entity and there is an Agent who is acting on behalf of the AISP, then the Agent **must** make the PSU aware that they are acting as an agent on behalf of the AISP and **must** also, display the AISP’s full trading name/brand name or registered company name whichever is the customer-facing brand of the AISP.

AISPs **must** also, populate the Agent company name in the ‘On behalf of’ field of the software statement, in order to inform the ASPSP about the agency relationship and allow the ASPSP to be able to display this information to the PSU (please refer to item #5). Only in instances where there is an Agent acting on behalf of the AISP, the ‘On Behalf of’ name **must** be displayed to the PSU. AISPs **must not** populate the ‘ On behalf of’ field with the details of their TSP.

The customer-facing entity **must** provide PSUs with sufficient information to enable them to make an informed decision. For example, detail the purpose for which the data will be used (including whether any other parties will have access to the information), the period over which it has been requested and when the consent for the account information will expire (consent could be ongoing or one-off).

For examples of what names **should** be displayed, please refer to [Consent Dashboard & Revocation Examples](https://standards.openbanking.org.uk/customer-experience-guidelines/dashboards/ais-consent-dashboard-revocation-refresh/latest/).

## ❸ Describe the data being requested

| Setting | Value |
| --- | --- |
| Level | Required |

The AISP **must** provide the PSU with a description of the data being requested using the structure and language recommended by OBL following customer research (see Data Cluster Structure & Language below) and ensure that this request is specific to only the information required for the provision of their account information service to the PSU.

The AISP **must** present the data at a Data Cluster level and allow the PSU to expand the level of detail to show each Data Permission. The AISP **should** only present those data clusters relevant for the product type in question. Where the request is for multiple product types then the detail shown in the data cluster **should** explain to the customer the product types to which it applies or state that it is shared across multiple product types.

Once PSU has consented, the PSU will be directed to their ASPSP. Please refer to section [Effective use of redirection screens](https://standards.openbanking.org.uk/customer-experience-guidelines/authentication-methods/redirection-section-b/latest/#Effective-use-redirection-screens) for relevant messaging.

## Snip from Wireframe

[https://standards.openbanking.org.uk/customer-experience-guidelines/account-information-services/account-information-consent/latest/](https://standards.openbanking.org.uk/customer-experience-guidelines/account-information-services/account-information-consent/latest/ "https://standards.openbanking.org.uk/customer-experience-guidelines/account-information-services/account-information-consent/latest/")

![](https://files.readme.io/c7e2418751cbc6c5550401d2575bde3cc5875777ba2d11a67d99d3201743e0e5-image.png)

![](https://files.readme.io/7a0ca8fd9a1ef59443578f69faa35caea86da5ca9343645c16bb656c379c4787-image.png)