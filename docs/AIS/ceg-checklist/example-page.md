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

| Setting     | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shown by    | Lumen                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Screen type | Form                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Guidance    | **Choose your bank**<br />We will build the data request around the information your bank supports.                                                                                                                                                                                                                                                                                                                                                                                           |
| Button      | Continue → Share your account information                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Callout     | 1 - AISPs **must** ask the PSU to identify their ASPSP before requesting consent, so that the consent request can be constructed in line with the ASPSP's data capabilities (which the ASPSP **must** make available to all TPPs). ASPSP implementation guides, which are located on the Open Banking Developer Zone, will have information about the ASPSP's data capabilities. \[a '1' in a red circle should appear on the screen and the above text to the right of the wireframe screen] |

We will tailor the data request to your bank.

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
        **Share your account information**
        You are giving permission to Lumen, not granting permission to make payments.<br /><br />**Why share?**<br />To provide a personal finance service, we analyse your income and spending. You get a consolidated view and, if you choose, a regular bills forecast.<br /><br />

        **What will be shared?**<br /><br />Your Account Details<br />Identify your accounts and show your available balances.

        - Your account name, number and sort-code
        - Your account balance

        **Your Account Transactions**<br /><br />Understand income and spending over the last 90 days.

        - Details of your transactions

        <br />**Your Regular Payments (optional)**<br />
        Add upcoming regular payments to your budget forecast.

        - Your Standing Orders
        - Your Direct Debits

        **Include regular payments**<br />Turn off to use spending analysis without a bills forecast.<br /><br />**For how long?**<br />Bank    \[Bank Name]<br />Transaction history    Previous 90 days<br />Access    Ongoing until disconnected<br />Reconfirm with Lumen    At least every 90 days<br /><br />**Who else sees the data?**<br /><br />No onward sharing is included in this account-sharing request. Optional partner insights are a separate example in Connections & lifecycle. Read the fictional privacy notice below.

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
  </tbody>
</Table>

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
        **Continue to \[Bank Name]**<br />You are leaving Lumen to authenticate in your bank's app.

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
        **Choose accounts to share**<br />Select the accounts Lumen will be able to access. This is account selection, not a second consent request.

        Joint-account data can include information about other account holders. This example assumes your bank profile permits sharing.

        - View requested data (optional)
        - Your Account Details
        - Your Account Transactions
        - Your Regular Payments (optional)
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

### Step: Meadow Bank accounts

| Setting | Value |
| --- | --- |
| Shown by | Meadow Bank |
| Screen type | Form |
| Guidance | **Choose accounts to share**<br />Select the accounts Lumen will be able to access. This is account selection, not a second consent request.<br /><br />Joint-account data can include information about other account holders. This example assumes your bank profile permits sharing.<br /><br />**View requested data (optional)**<br />- Your Account Details<br />- Your Account Transactions<br />- Your Regular Payments (optional) |
| Button | Continue with selected accounts → Redirect from bank |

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