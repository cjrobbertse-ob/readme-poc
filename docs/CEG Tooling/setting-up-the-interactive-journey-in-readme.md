---
title: Setting up the interactive journey in ReadMe
deprecated: false
hidden: true
metadata:
  robots: index
---
This guide is for editors setting up the sample journey (AIS Access for PSUs from Corporate Entities) in ReadMe. It assumes the custom component **CEGJourneyExplorer** is already installed. You won't need to write any code, only copy text and change page settings.

## Before you start

- **Find the files.** They are in the `readme/pages` folder of the project. Open each one in a plain text editor such as TextEdit or Notepad, not Word.
- **The settings block.** Every file starts with a short block between two `---` lines, for example:

  ```
  ---
  title: CEG interactive journeys catalogue
  hidden: true
  ---
  ```

  **Don't paste this block into ReadMe.** It tells you the page title, and `hidden: true` means you should hide the page. Copy everything **below** the second `---` line.
- **Page URLs (slugs) must match exactly.** The tool finds pages by their URL, so set each page's slug exactly as shown below, in lower case with hyphens. You change the slug in the page settings in ReadMe. \[Behind the 3 dots next to the page title when in Edit mode]
- **If tables or tags don't come out right.** If pasted tables show as plain lines of `|` characters, or `<CEGJourneyExplorer ... />` shows as text, switch the editor to its Markdown/MDX (raw) view and paste there.

## Step 1: Create the catalogue page (hidden)

1. Create a new page titled **CEG interactive journeys catalogue**.
2. Set the slug to `ceg-journeys-catalogue`.
3. Paste in the content of `ceg-journeys-catalogue.md`, starting below the settings block.
4. Set the page to **Hidden**, then publish it.

## Step 2: Check that the tool can read pages (important)

1. Open a **private/incognito** browser window, so you aren't signed in.
2. Go to `https://<your-site>/docs/ceg-journeys-catalogue.md`, using your ReadMe site address in place of `<your-site>`.
3. **You should see** the page text, including the tables and lines with `|` characters.
4. **If you see a sign-in page, "Page not found" or an error, stop here** and send the result to the technical contact. The tool can't work until this works.

## Step 3: Update the existing guidance page

1. Open the existing page **AIS Access for PSUs from Corporate Entities**.
2. Note its slug. The tool expects `ais-access-corporate-entities`. If it's different, see "If the guidance page has a different slug" at the end.
3. Replace the page body with the content of `ais-access-corporate-entities.md`, starting below the settings block. This adds:
   - a small table at the top with the CEG version, source and links
   - each numbered checklist item in the new format: a heading, a small table (Type, Classification, Checklist ref), then the published wording
   Keep the wording exactly as published.
4. Keep this page **visible**, then publish it. It stays searchable as normal.

## Step 4: Create the wireframes page (hidden)

1. Create a new page titled **Wireframes: AIS Access for PSUs from Corporate Entities**.
2. Set the slug to `ais-access-corporate-entities-wireframes`.
3. Paste in the content of `ais-access-corporate-entities-wireframes.md`, starting below the settings block.
4. Set the page to **Hidden**, then publish it.

## Step 5: Create the customer page (visible)

1. Create a new page titled **Interactive journey: AIS Access for PSUs from Corporate Entities**.
2. Set the slug to `interactive-ais-access-corporate-entities`.
3. The page body is this single line and nothing else:

```
<CEGJourneyExplorer catalogue="ceg-journeys-catalogue" journey="ais-access-corporate-entities-wireframes" />
```

Copy it exactly, including the capital letters, quotation marks and `/>` at the end. If your editor has a **/** menu for components, you can insert **CEGJourneyExplorer** from it, but you still need the `catalogue="..."` and `journey="..."` parts. In that case use the raw view and paste the line.

4. Publish it.

**Live check.** The same line runs below. If it shows the phone-style wireframe with numbered roundels, the component and the pages it reads are working.

<CEGJourneyExplorer catalogue="ceg-journeys-catalogue" journey="ais-access-corporate-entities-wireframes" />

## Step 6: Create the review page (hidden)

This page is for editors only. It flags mistakes in the tables and shows where each guidance item comes from.

1. Create a new page titled **Review: CEG interactive journeys**.
2. Set the slug to `ceg-journey-review`.
3. Paste in this single line:

```
<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="ais-access-corporate-entities-wireframes" />
```

4. Set the page to **Hidden**, then publish it.

**Live check.** The same line runs below. It should show **0** errors, **0** warnings and **Ready to publish**. One note about the illustrative "Request received" screen is expected.

<CEGJourneyExplorer mode="review" catalogue="ceg-journeys-catalogue" journey="ais-access-corporate-entities-wireframes" />

## Step 7 (optional): Create the validation page (hidden)

This page shows the published CEG wireframe above the interactive version, with a checklist for comparing them.

1. Create a new page titled **Validate: AIS Access for PSUs from Corporate Entities**.
2. Set the slug to `validate-ais-access-corporate-entities`.
3. Paste in the content of `validate-ais-access-corporate-entities.mdx`, starting below the settings block.
4. Set the page to **Hidden**, then publish it.

## Step 8: Check it works

1. **Customer page.** Open the customer page from Step 5. You should see a phone-style wireframe with a stage map above it and numbered roundels.
   - Select a roundel. The guidance panel should open.
   - Click through the journey to "Thank you".
   - Try **Restart** and a different **Scenario**.
2. **Review page.** Open the review page from Step 6. It should show **0** errors and **Ready to publish**. If it lists any errors or warnings, each message says which table and row to fix.
3. **Guidance page.** Check that it still reads normally and that the "Open the interactive journey" link works.

## If something goes wrong

| What you see                                                                 | What to do                                                                                                                                    |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| "The journey list could not be loaded" or "This journey could not be loaded" | Check that the page slug named in the message matches the ReadMe page's slug exactly, and that the page is published, not draft.              |
| `<CEGJourneyExplorer … />` shows as plain text                               | Re-enter the line in the editor's raw (Markdown/MDX) view. Check that the component is named exactly `CEGJourneyExplorer`.                    |
| Tables show as lines of `\|` characters                                      | Paste again in the raw view.                                                                                                                  |
| A roundel opens with no guidance                                             | On the guidance page, check that the numbered heading (for example "### 2. CEG Checklist Requirement") is still there and correctly numbered. |
| The Step 2 check fails                                                       | Stop and contact the technical contact. This is a ReadMe access setting, not a content problem.                                               |

## If the guidance page has a different slug

Don't change the existing slug, because other links may use it. Instead, replace `ais-access-corporate-entities` with the real slug in two places:

1. On the wireframes page, in the **Journey** table, on the **Guidance page** row.
2. On the catalogue page, in the **Journeys** table, in the **Guidance page** column of the AIS Access for PSUs from Corporate Entities row.

Then publish both pages.

For day-to-day editing after setup, such as moving roundels or changing screen text, see `authoring/author-guide.md`.