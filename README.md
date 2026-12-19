# Arcade Clash Hub — Account Deletion page

This is a static GitHub Pages site for the Google Play account/data deletion URL.

## Publish with GitHub Pages

1. Create a public GitHub repository, for example `arcade-clash-hub-account-deletion`.
2. Upload `index.html` to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

The URL will usually be:

`https://YOUR-GITHUB-USERNAME.github.io/arcade-clash-hub-account-deletion/`

Use that exact published URL in Google Play Console under the app's Data safety / account deletion section.

## Before submitting to Google Play

- Confirm that the email address `SantoryuGaming@gmail.com` is monitored.
- Make sure your team can identify and verify a player's account.
- Implement deletion in the game/backend and all connected data stores. This page alone does not delete data automatically.
- Update the page's data list and retention explanation if your actual data practices differ.
- Provide an in-app account deletion path as well if your app allows users to create accounts.
- Test the email button on mobile and desktop.

## Important implementation note

This page currently submits requests by email. It does not itself authenticate users, call a backend, or delete accounts. You must process verified requests and actually delete/anonymize the applicable account data. Do not claim data is deleted automatically.
