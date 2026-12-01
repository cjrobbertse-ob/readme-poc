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

| Setting     | Value                           |
| ----------- | ------------------------------- |
| Shown by    | Provider                        |
| Screen type | Information                     |
| Guidance    | Start with the customer benefit |
| Button      | Continue → Choose your bank     |

See your balances and spending together, without switching between banking apps.

### Step: Choose your bank

| Setting     | Value                              |
| ----------- | ---------------------------------- |
| Shown by    | Provider                           |
| Screen type | Form                               |
| Guidance    | Choose the bank before AIS consent |
| Button      | Continue → Choose what to share    |

We will tailor the data request to your bank.

### Questions

| Question  | Answer type | Options                 | Required? | Error message              |
| --------- | ----------- | ----------------------- | --------- | -------------------------- |
| Your bank | Choice      | Birch Bank, Meadow Bank | Yes       | Choose a bank to continue. |

### Branches

| If                             | Then go to       |
| ------------------------------ | ---------------- |
| Scenario is "Bank unavailable" | Bank unavailable |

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