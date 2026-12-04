# Limetry CI Privilege Gate

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Limetry%20CI-orange?logo=github)](https://github.com/marketplace/actions/limetry-ci-privilege-gate)
[![npm](https://img.shields.io/npm/v/@limetry/ci)](https://www.npmjs.com/package/@limetry/ci)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

GitHub Action that evaluates **CI privilege** and **deploy** intents with
[Limetry](https://limetry.com) **before** a workflow loads secrets, OIDC, or
production credentials.

> [!NOTE]
> Untrusted code and credential steps must not share a job. This Action classifies
> the GitHub event (trusted allowlist vs pull_request / issues / etc.) and asks
> Limetry to allow or deny `ci_privilege` / `deploy` against your ActionPolicy.

## Get started (Cloud)

Fastest path — token attached to your Limetry Cloud account:

```bash
npm install -g @limetry/cli
limetry setup --yes
# Cloud defaults → browser opens limetry.com → sign in / sign up
limetry token create --name github-actions --scopes policy:evaluate actions:record
# or https://app.limetry.com/app/tokens after setup
```

Store the one-time secret as `LIMETRY_API_KEY`. API default is
`https://api.limetry.com` (no base URL override needed for Cloud).

```yaml
- uses: limetry/limetry-ci@v1
  with:
    limetry_api_key: ${{ secrets.LIMETRY_API_KEY }}
    policy_id: ${{ vars.LIMETRY_CI_POLICY_ID }}
    action_type: deploy          # or ci_privilege
    require_trusted: "true"
```

Pin a release tag (`@v1`, `@v1.2.107`, …). The Action runs published
[`@limetry/ci`](https://www.npmjs.com/package/@limetry/ci) via `npx` unless a
release ships a vendored `dist/`.

Apply sample policies (after setup):

```bash
limetry policy apply --file policies/ci-privilege.json
limetry policy apply --file policies/deploy.json
```

Self-hosted nodes work the same; point `limetry setup` at your API and set
`limetry_base_url` when it is not Cloud.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `limetry_api_key` | yes | — | Limetry bearer token |
| `policy_id` | yes | — | ActionPolicy id |
| `limetry_base_url` | no | `https://api.limetry.com` | API base URL |
| `agent_id` | no | `github_actions` | Agent id on the ActionIntent |
| `action_type` | no | `ci_privilege` | `ci_privilege` or `deploy` |
| `require_trusted` | no | `true` | Fail on untrusted events (PRs, issues, …) |
| `fail_on_approval_required` | no | `true` | Fail when Limetry returns `approval_required` |
| `package` | no | `@limetry/ci` | npm spec override |

## Outputs

| Output | Description |
| --- | --- |
| `decision` | `allow`, `deny`, or `approval_required` |
| `approval_id` | Pending approval id when applicable |
| `decision_id` | Limetry decision id |
| `receipt_digest` | HMAC receipt digest bound to the intent |

## Example workflow

See [`examples/workflow.yml`](./examples/workflow.yml). Sample policies:
[`policies/`](./policies/).

## Support

- Product / docs: [limetry.com](https://limetry.com) · [limetry.org/docs](https://limetry.org/docs)
- Contact: [limetry.com/contact](https://limetry.com/contact) · hello@limetry.org
- Privacy: [limetry.org/privacy](https://limetry.org/privacy)
- Issues: [github.com/limetry/limetry-ci/issues](https://github.com/limetry/limetry-ci/issues)
- Implementation: [`@limetry/ci`](https://www.npmjs.com/package/@limetry/ci) ([monorepo source](https://github.com/limetry/limetry/tree/main/packages/ci))

## License

MIT © Limetry
