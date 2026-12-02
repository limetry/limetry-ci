# Security

Report vulnerabilities privately to **hello@limetry.org** (or via
[limetry.org/contact](https://limetry.org/contact)). Please do not open a public
issue for security-sensitive reports.

This Action evaluates CI/deploy intents against your Limetry ActionPolicy. Keep
`LIMETRY_API_KEY` in GitHub Actions secrets; never commit tokens. Prefer
`require_trusted: "true"` before any step that loads production credentials.
