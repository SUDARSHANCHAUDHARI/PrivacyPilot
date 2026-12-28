# Changelog

All notable changes to PrivacyPilot will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.7] — 2026-12-28

### Fixed
- `policy-verifier` no longer fails a policy because the contact email appears in Data Retention,
  Children's Privacy or Your Rights, where the template puts it (#39)
- `/privacypilot:generate` uses the configured developer name as well as the company, and the policy
  shows both (#39)
- The template no longer claims 90-day retention or HTTPS for all traffic, which the scan cannot
  prove (#39)
- `DOCUMENTATION.md` covers `/privacypilot:data-safety` and `policy-verifier` (#39)

## [1.0.1] to [1.0.6] — 2026-12-11 to 2026-12-28

### Added
- Plugin icon for the Claude plugin directory
- `/privacypilot:data-safety` — drafts the Play Console Data Safety answers from the manifest and
  Gradle scan, marks every answer the files cannot prove as CONFIRM, and takes its inputs as
  arguments so it also runs non-interactively
- `policy-verifier` agent — checks a generated policy against the scan with a fixed 9-point
  checklist: unfilled `{{PLACEHOLDER}}` tokens, undisclosed sensitive permissions or SDKs,
  advertising ID, data deletion, contact, effective date, markup in names, unsupported claims

### Changed
- README, plugin description, GDPR and Data Safety skills, and the audit and generate reports now say
  that PrivacyPilot is not legal advice (#35)
- `/privacypilot:generate` runs `policy-verifier` after writing the policy and holds back the deploy
  suggestion until every check passes (fixes raw placeholder tokens reaching the live page)
- `/privacypilot:github-page` no longer runs `git push`. It gives you the upload page, you publish
  with your own GitHub login, and it checks the live page (#30)
- The policy template is now a Markdown file with the same HTML in a fenced block, and `AGENTS.md`
  is removed, so the plugin only ships files the Claude plugin directory accepts (#33)

### Fixed
- `plugin.json` has a `version` again, and it matches the GitHub release. Installed copies update when
  that number goes up, so every release must raise it (#37)

## [1.0.0] — 2026-04-05

### Added
- `/privacypilot:generate` — full privacy policy generation from `AndroidManifest.xml` and Gradle files
- `/privacypilot:audit` — compliance gap audit against an existing policy
- `/privacypilot:github-page` — one-command deploy to GitHub Pages
- `/privacypilot:update` — diff-based policy update when permissions or SDKs change
- `manifest-reader` agent — parses all `<uses-permission>` tags and categorises by sensitivity
- `sdk-detector` agent — detects 20+ third-party SDKs and their data collection practices
- `policy-writer` agent — generates clean, mobile-friendly, self-contained HTML
- `permission-data-map` skill — complete Android permission → data type mapping table
- `sdk-disclosure-rules` skill — rules for disclosing third-party SDK data collection
- `github-pages-deploy` skill — GitHub Pages deployment pattern for any Android developer
- `gdpr-compliance` skill — GDPR, CCPA, and COPPA requirements reference
- `play-data-safety` skill — Play Console Data Safety form completion guide
- HTML template with `{{PLACEHOLDER}}` tokens for policy generation
- Full GDPR (EEA), CCPA (California), and COPPA (children's privacy) sections
- Support for AdMob, Firebase Analytics, Firebase Crashlytics, Firebase Auth, Adjust, AppsFlyer, Facebook Audience Network, and more
- MIT License
