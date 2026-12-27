---
name: github-pages-deploy
description: Publishing privacy policy HTML on GitHub Pages for Android apps. Use when publishing or updating a privacy policy on GitHub Pages, or explaining how it is published.
---

## GitHub Pages Publishing Pattern

### URL convention
`https://${user_config.github_username}.github.io/[appname-lowercase]-privacy-policy/`

Example:
- App `YourAppName` → `https://your-username.github.io/yourappname-privacy-policy/`

### Repository naming
`[appname-lowercase]-privacy-policy`

Example: `yourapp-privacy-policy`

`[appname-lowercase]` is the app name lowercased with every character outside `a-z0-9-` removed. It goes into URLs, so never use the raw name.

### Who does what
The user publishes with their own GitHub login. Do not run git or `gh` against GitHub for them. Prepare `privacy-policy/index.html`, give the steps, then check the public page.

### One-time setup per app
1. Create a public repo on GitHub with a README: `${user_config.github_username}/[appname-lowercase]-privacy-policy`
2. Upload `index.html` (see below)
3. Enable GitHub Pages: repo Settings → Pages → Source: main branch / root
4. URL goes live in 1–2 minutes

### Upload or update
1. Open `https://github.com/${user_config.github_username}/[appname-lowercase]-privacy-policy/upload/main`
2. Drag in `privacy-policy/index.html` and click "Commit changes". An existing `index.html` is replaced

### Check the live page
After the upload, fetch the public page (no login needed):
`https://${user_config.github_username}.github.io/[appname-lowercase]-privacy-policy/`

If 404, check GitHub Pages is enabled in repo Settings.

### Single file setup
The entire privacy policy should be one self-contained `index.html`:
- No external CSS files
- No external JS files
- No CDN links
- All styling inline or in `<style>` tag
- Loads fast, works offline, no dependencies

### Play Console URL field
In Play Console → Store Presence → Store Settings → Privacy policy:
Enter: `https://${user_config.github_username}.github.io/[appname-lowercase]-privacy-policy/`
