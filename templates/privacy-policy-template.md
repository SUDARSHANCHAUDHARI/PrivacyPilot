Base HTML for the generated privacy policy: use only what is inside the fenced block, and replace every `{{PLACEHOLDER}}` token.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Privacy Policy — {{APP_NAME}}</title>
<style>
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; color: #333; line-height: 1.6; }
  h1 { color: #1a1a1a; border-bottom: 2px solid #eee; padding-bottom: 10px; }
  h2 { color: #2a2a2a; margin-top: 30px; }
  a { color: #0066cc; }
  .last-updated { color: #666; font-size: 0.9em; }
  ul { padding-left: 20px; }
  li { margin: 6px 0; }
</style>
</head>
<body>

<h1>Privacy Policy</h1>
<p class="last-updated">Last updated: {{DATE}}</p>

<p>{{APP_NAME}} ("we", "us", or "our") operates the {{APP_NAME}} mobile application (the "App"). This page informs you of our policies regarding the collection, use, and disclosure of personal data when you use our App and the choices you have associated with that data.</p>

<h2>Information We Collect</h2>

{{PERMISSIONS_SECTION}}

{{SDK_SECTION}}

<h2>How We Use Your Information</h2>
<p>We use the collected data for the following purposes:</p>
<ul>
{{USAGE_LIST}}
</ul>

<h2>Third-Party Services</h2>
<p>Our App uses the following third-party services that may collect information used to identify you:</p>
{{THIRD_PARTY_LIST}}

<h2>Data Retention</h2>
<p>We retain collected information for as long as necessary to provide our services. Crash reports and analytics data are retained for up to 90 days. If you wish to request deletion of your data, please contact us at {{CONTACT_EMAIL}}.</p>

<h2>Data Security</h2>
<p>We value your trust and use commercially acceptable means to protect your information. All data transmitted between the App and our servers is encrypted using HTTPS. However, no method of transmission over the internet or electronic storage is 100% secure.</p>

<h2>Children's Privacy</h2>
<p>Our App is not directed to children under the age of 13. We do not knowingly collect personally identifiable information from children under 13. If you are a parent or guardian and believe your child has provided us with personal information, please contact us at {{CONTACT_EMAIL}}.</p>

<h2>Your Rights</h2>
<p>You have the right to:</p>
<ul>
  <li>Access the personal data we hold about you</li>
  <li>Request correction of inaccurate data</li>
  <li>Request deletion of your data</li>
  <li>Object to our processing of your data</li>
  <li>Opt out of personalized advertising (via device settings → Google → Ads)</li>
</ul>
<p>To exercise these rights, contact us at {{CONTACT_EMAIL}}.</p>

{{GDPR_SECTION}}

<h2>Changes to This Privacy Policy</h2>
<p>We may update our Privacy Policy from time to time. We will notify you of any changes by posting the new Privacy Policy on this page and updating the "last updated" date. You are advised to review this Privacy Policy periodically for any changes.</p>

<h2>Contact Us</h2>
<p>If you have any questions about this Privacy Policy, please contact us:</p>
<ul>
  <li>Email: {{CONTACT_EMAIL}}</li>
  <li>Developer: {{DEVELOPER_NAME}}</li>
  <li>Country: {{COUNTRY}}</li>
</ul>

</body>
</html>
```
