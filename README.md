# Notequill — support & privacy site

Static site used for the App Store **Support URL**, **Privacy Policy URL**, and
**Marketing URL**. No build step, no framework, no JavaScript.

```
index.html      landing page
support.html    Support URL
privacy.html    Privacy Policy URL
style.css
icon.png        app icon (256 px)
favicon.png     favicon (64 px)
screenshots/    marketing screenshots (JPEG, 1440 × 900)
```

## Before publishing

The contact address and copyright are already set to the values used by the
app. Change them in all three HTML files if needed:

| Value | Current setting |
|---|---|
| Support email | `zmy12006@163.com` |
| Publisher | `Mingyuan Zhang` |
| Copyright | `© 2026 Mingyuan Zhang. All rights reserved.` |

## Publish on GitHub Pages

The site is prepared for the repository `zmy12006/notequill`.

1. Create a **public** repository at <https://github.com/new> named
   `notequill`. Do not add a README, license, or `.gitignore` — this folder
   already has them.
2. From this folder, push the site:

   ```sh
   git push -u origin main
   ```

   If the repository is empty, the remote is already configured as
   `git@github.com:zmy12006/notequill.git`.
3. Repo → **Settings → Pages**.
4. **Source:** Deploy from a branch.
5. **Branch:** `main`, **Folder:** `/ (root)`. Save.
6. Wait for the green check. URLs:

   ```
   https://zmy12006.github.io/notequill/
   https://zmy12006.github.io/notequill/support.html
   https://zmy12006.github.io/notequill/privacy.html
   ```

The repository must be public for free GitHub Pages. The Pages site appears
within a minute or two after the first deployment.

## Paste into App Store Connect

- **Support URL** → `https://zmy12006.github.io/notequill/support.html`
- **Privacy Policy URL** → `https://zmy12006.github.io/notequill/privacy.html`
- **Marketing URL** → `https://zmy12006.github.io/notequill/` (optional)

## Check before submitting

- Open all three URLs in a private window — no login should be required.
- Check the layout on a phone.
- Confirm the email address receives mail.
- Keep the pages online for as long as the app is on the App Store.
- Do not rename the repository later; it would break the URLs.

## Updating

Edit the HTML files, commit, and push to `main`. GitHub Pages redeploys
automatically. Screenshots can be replaced in `screenshots/` as long as the
file names stay the same.
