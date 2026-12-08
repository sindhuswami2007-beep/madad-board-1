# Madad Board

A responsive community help board where people can post needs and offers for food,
medicine, rides, tickets, property, and other help.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a browser.

No build command is required.

## Publish with GitHub Pages

1. Create a new GitHub repository named `madad-board`.
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The public URL will appear in Settings → Pages.

## Important limitations before public launch

- Posts are currently stored in the visitor's own browser using `localStorage`.
  Different visitors do **not** share posts. Clearing browser data can remove local posts.
- There is no sign-in, shared database, moderation, or server-side access control.
- The Gemini assistant calls Google's API directly from the browser. A key entered by a
  visitor is stored in that browser and can be inspected by that visitor. Do not put a
  private/shared API key in the source code or commit it to GitHub.
- The sample listings and contact details in the starter data are demonstration content,
  not verified real offers. Remove or replace them before presenting the site as live.
- Before opening this to the public, add authentication, a backend/database, moderation,
  privacy protections, and safeguards for contact details and in-person interactions.

GitHub Pages hosts static files; it does not provide the backend or shared database needed
for a multi-user community board.
