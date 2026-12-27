# PrivacyPilot — Claude Code Plugin

> Scan your `AndroidManifest.xml` and Gradle files, generate a Play Store-compliant privacy policy, and publish it on GitHub Pages with guided steps.

[![Release](https://img.shields.io/github/v/release/SUDARSHANCHAUDHARI/PrivacyPilot?color=blue)](https://github.com/SUDARSHANCHAUDHARI/PrivacyPilot/releases/latest)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Claude%20Code-blueviolet)
![Target](https://img.shields.io/badge/target-Android%20%2F%20Google%20Play-brightgreen)

**Not legal advice.** PrivacyPilot gives general information and drafts for you to review. It is not a lawyer and does not replace professional advice. For your own situation, ask a qualified lawyer.

---

## What It Does

1. Reads `AndroidManifest.xml` — detects every permission
2. Reads `build.gradle` / `libs.versions.toml` — detects every third-party SDK
3. Maps permissions and SDKs to the exact data they collect
4. Generates a complete, mobile-friendly HTML privacy policy
5. Guides you through publishing it on GitHub Pages, checks the live page and gives you the URL for Play Console

## Why This Exists

Manually maintaining privacy policies across 22+ apps was producing drift. Policies went out of sync when new permissions were added. URLs were sometimes missing from Play Console submissions. Each new app required remembering to create a policy, host it, and submit the URL.

PrivacyPilot automates the entire policy lifecycle: it reads what your app actually collects (from the manifest and Gradle files), generates a compliant HTML policy, and helps you publish it at a predictable GitHub Pages URL. Every app gets a policy URL on first release. Policy updates are one command when permissions change.


---

## Install

With Claude Code 2.1.275 or later, one line is enough:
```bash
/plugin install privacypilot --marketplace SUDARSHANCHAUDHARI/PrivacyPilot
```

On an older version, use two steps.

**Step 1 — Add the marketplace**
```bash
/plugin marketplace add SUDARSHANCHAUDHARI/PrivacyPilot
```

**Step 2 — Install the plugin**
```bash
/plugin install privacypilot
```

When you enable the plugin, Claude Code prompts you for your developer details once (name, company, email, GitHub username, country). These are stored globally and used automatically in every project.

---

## Commands

| Command | Description |
|---|---|
| `/privacypilot:generate` | Scan manifest + Gradle, generate complete privacy policy HTML |
| `/privacypilot:audit` | Audit an existing policy for compliance gaps |
| `/privacypilot:github-page` | Publish the generated policy on GitHub Pages |
| `/privacypilot:update` | Update an existing policy when permissions or SDKs change |
| `/privacypilot:data-safety` | Draft the Play Console Data Safety form answers from the same scan |

---

## Quick Start

**1. Generate your policy**
```
/privacypilot:generate
```
Provide your `AndroidManifest.xml` path, `build.gradle` path, app name, and package name. Output is saved to `privacy-policy/index.html`.

**2. Publish on GitHub Pages**
```
/privacypilot:github-page
```
Shows where the policy goes and the upload steps. You upload the file with your own GitHub login, then it checks the live page.

**3. Add the URL to Play Console**

`Store Presence → Store Settings → Privacy policy URL`

---

## How It Works

```
AndroidManifest.xml ──► manifest-reader ──┐
                                           ├──► policy-writer ──► privacy-policy/index.html ──► policy-verifier
build.gradle ────────► sdk-detector ───────┘
```

- **manifest-reader** — extracts and categorizes all permissions
- **sdk-detector** — identifies third-party SDKs and their data collection practices
- **policy-writer** — generates a complete, Play Store-compliant HTML privacy policy
- **policy-verifier** — checks the generated policy against the scan with a fixed 9-point checklist
  (unfilled placeholders, undisclosed permissions or SDKs, deletion, contact, date, markup in names)

---

## GitHub Pages URL Convention

```
https://[github-username].github.io/[appname-lowercase]-privacy-policy/
```

This URL goes directly into Play Console → Store Settings → Privacy Policy.

---

## Compliance Coverage

- Google Play Data Safety form
- GDPR (EU users)
- CCPA (California users)
- COPPA (children's privacy statement)

---

## Requirements

- [Claude Code](https://claude.ai/code) installed and authenticated
- Git installed and configured
- GitHub account
- Android project with `AndroidManifest.xml` and `build.gradle`

---

## Plugin Structure

```
PrivacyPilot/
├── .claude-plugin/
│   ├── plugin.json              # Plugin manifest + userConfig
│   └── marketplace.json         # Marketplace manifest
├── commands/                    # /privacypilot:generate|audit|github-page|update|data-safety
├── agents/                      # manifest-reader, sdk-detector, policy-writer, policy-verifier
├── skills/                      # permission-data-map, sdk-disclosure-rules,
│                                #   gdpr-compliance, play-data-safety, github-pages-deploy
├── templates/
│   └── privacy-policy-template.md
├── README.md
├── CHANGELOG.md
└── LICENSE
```

---

## Troubleshooting

**SDK not detected** — If using a version catalog, provide the `libs.versions.toml` path alongside `build.gradle.kts`.

**GitHub Pages 404** — Go to repo Settings → Pages → Source: main / root → Save. Takes 1–2 minutes.

**Policy URL rejected by Play Console** — Verify the URL returns HTTP 200 before submitting.

---

## Author

**SUDARSHANCHAUDHARI** — [github.com/SUDARSHANCHAUDHARI](https://github.com/SUDARSHANCHAUDHARI)
SudarshanTechLabs

---

## Documentation

For full details — all detected permissions, all SDKs, compliance coverage, GitHub Pages setup guide, and plugin architecture — see [DOCUMENTATION.md](DOCUMENTATION.md).

---

## License

MIT — see [LICENSE](LICENSE)

---

## About

I'm Sudarshan Kishor Chaudhari, a Senior Quality Engineer, Test Automation specialist, and AI systems builder based in Bangkok, Thailand.

I have 13+ years of experience in software quality engineering, working across SaaS, fintech, gaming, web, mobile, cloud, and digital signage platforms. My background combines hands-on test automation with QA leadership, test strategy, CI/CD, release quality, production investigation, and cross-platform validation.

Alongside my professional QA career, I run [SudarshanTechLabs](https://sudarshantechlabs.com/), my independent engineering and product lab where I design, build, test, and ship software across Android, web, AI, cybersecurity, developer tooling, and cross-platform applications.

### What I work on

- ⚙️ **Quality Engineering & Test Automation** — Playwright, Selenium, Cypress, Appium, API testing, automation frameworks, end-to-end testing, CI/CD, release gates, GitHub Actions, risk-based testing, and production validation
- 🤖 **AI Systems & Automation** — AI agents, multi-agent orchestration, MCP servers, AI-assisted QA, prompt tooling, developer workflows, automation systems, and Claude Code plugins
- 📱 **Mobile & Cross-Platform Applications** — Android applications built with Kotlin and Jetpack Compose, Google Play releases, automated build and publishing pipelines, and cross-platform development spanning iOS, web, Windows, and macOS
- 🌐 **Web Applications & Platforms** — Full-stack applications using Next.js, TypeScript, Firebase, Cloudflare, REST APIs, and modern web infrastructure
- 🛠️ **Developer Tooling & CLI Engineering** — Rust, Python, TypeScript, CLI utilities, multi-repository tooling, build automation, release tooling, and engineering productivity systems
- 🛡️ **Cybersecurity & Observability** — Threat detection, log analysis, security auditing, vulnerability assessment, monitoring, and security-focused developer tools
- 📺 **Digital Signage & Device Platforms** — Content validation, playback testing, device compatibility, production investigation, monitoring, and QA across diverse hardware and operating-system environments

My work sits at the intersection of quality engineering, automation, AI, and software development. I approach products with a QA mindset from the beginning: understanding failure modes, designing for testability, automating repetitive work, and building release confidence into the engineering process.

Through SudarshanTechLabs, I also build products and tools from idea to production, covering architecture, development, testing, CI/CD, release automation, monitoring, and ongoing maintenance.

🌐 [sudarshantechlabs.com](https://sudarshantechlabs.com/) · 💼 [LinkedIn](https://linkedin.com/in/sudarshan-chaudhari) · 🐙 [GitHub](https://github.com/SUDARSHANCHAUDHARI) · ✉️ [sunny.sudarshan@gmail.com](mailto:sunny.sudarshan@gmail.com)
