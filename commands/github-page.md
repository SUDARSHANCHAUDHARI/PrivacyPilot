---
description: Guide publishing the generated privacy policy on GitHub Pages, then check the live page.
---

Guide publishing the generated privacy policy on GitHub Pages, then check the live page.

## Steps

1. Ask for:
   - App name (e.g. YourApp)
   - Confirm the target repo name: `[appname-lowercase]-privacy-policy`
   - `[appname-lowercase]` is the app name lowercased with every character outside `a-z0-9-` removed. Stop if it is empty. It goes into the URLs below, so never use the raw name.

2. Check that `privacy-policy/index.html` exists in the current project. If not, stop and tell the user to run `/privacypilot:generate` first.

3. Show the publishing plan:
   ```
   PUBLISHING PLAN
   ───────────────
   Repo: ${user_config.github_username}/[appname-lowercase]-privacy-policy
   GitHub Pages URL: https://${user_config.github_username}.github.io/[appname-lowercase]-privacy-policy/
   Branch: main
   File: index.html
   ```

4. If the GitHub repo does not exist yet, tell the user to create it:
   - Go to github.com/new
   - Name: `[appname-lowercase]-privacy-policy`
   - Set to Public (required for GitHub Pages)
   - Tick "Add a README file", so the `main` branch exists

5. Tell the user to publish the file with their own GitHub login. Do not run git or `gh` against GitHub for them:
   - Open `https://github.com/${user_config.github_username}/[appname-lowercase]-privacy-policy/upload/main`
   - Drag in `privacy-policy/index.html` from this project (give the full path)
   - Click "Commit changes". An existing `index.html` is replaced

6. The first time, tell the user to turn on GitHub Pages:
   - Repo Settings → Pages → Source: Deploy from a branch → main → / (root) → Save
   - The page goes live in 1–2 minutes

7. When the user says it is done, fetch the public page (no login needed) and check that it shows the same effective date as `privacy-policy/index.html`:
   `https://${user_config.github_username}.github.io/[appname-lowercase]-privacy-policy/`
   - 404: Pages is not on yet, or is still building. Wait a minute and check once more
   - Old date: the upload is missing or is still building

8. Remind the user to add this URL to Play Console:
   `Store Presence → Store Settings → Privacy policy URL`
