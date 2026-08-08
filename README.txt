# Journaling Prompt Webpage

This folder contains a single-file journaling prompt webpage using the prompts from the supplied spreadsheet.

## What it does

- Displays one random prompt from the spreadsheet's 49 prompts.
- **New Prompt** displays another random prompt and avoids immediately repeating the current one.
- Provides a writing box.
- **Clear Writing** clears the text box.
- Does not use localStorage, cookies, a database, analytics, forms, or network requests.
- Nothing written in the text box is submitted or recorded by the webpage.
- The page is mobile-friendly and can be opened from a QR code once it has a public web address.

## Easiest way to make it accessible by QR code

### Option 1: GitHub Pages (free)

1. Create/sign into a GitHub account.
2. Create a new repository.
3. Upload `index.html` to the repository.
4. In the repository, open **Settings → Pages**.
5. Choose **Deploy from a branch**, select the main branch, and save.
6. GitHub will provide a public webpage address.
7. Use that address to create a QR code.

### Important privacy note

The webpage itself does not save or transmit writing. However, the hosting service may have ordinary server access logs (for example, the fact that the page was visited). The writing text is never sent to the hosting service by this page.

## QR code

A QR code cannot reliably contain all of the prompts itself because the prompt list is too large. The QR code should point to the public webpage URL after hosting.
