# SkillTotal Action

[SkillTotal](https://skilltotal.com) by AIR checks whether an AI agent add-on is safe before you install it. This Action brings it to your pull requests: it checks the agent add-ons (skills, MCP servers, plugins, hooks, rules) that a pull request adds or changes, against your organization's SkillTotal policy. It writes the result to the job summary and to a SARIF file for code scanning, and fails the job when the policy blocks an add-on.

The setup pull request SkillTotal opens in each protected repository adds this workflow for you. You don't need a secret: the Action proves which repository is asking with GitHub's OIDC token.

## The check to require

Require the **SkillTotal** check that the SkillTotal GitHub App posts, not this job. The App's check covers every pull request, including those from forks. This job reads the same run as that check, once per commit, and adds the job summary and SARIF. Each commit is evaluated once, on SkillTotal's side, and counts as one CI check on your plan.

## Usage

```yaml
name: SkillTotal

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions: {}

jobs:
  skilltotal:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write # GitHub's OIDC token: no secret to add
    steps:
      - uses: skilltotal/action@<full commit SHA>
```

Pin the Action by its full commit SHA, as the setup pull request does.

To upload the SARIF file to code scanning, add a step after it. This needs `security-events: write`, and code scanning must be available on the repository. Keep the `sarif-file != ''` condition: when SkillTotal didn't check the add-ons (checks paused, the plan limit reached, SkillTotal unavailable, or a change it can't read), the Action writes no SARIF, so code scanning keeps the alerts it has instead of closing them:

```yaml
      - id: skilltotal
        uses: skilltotal/action@<full commit SHA>
      - if: always() && steps.skilltotal.outputs.sarif-file != ''
        uses: github/codeql-action/upload-sarif@<full commit SHA>
        with:
          sarif_file: ${{ steps.skilltotal.outputs.sarif-file }}
          category: skilltotal
```

## Inputs

| Input | Default | What it does |
|---|---|---|
| `api-url` | `https://api.skilltotal.com` | The SkillTotal API. |
| `api-key` | empty | An organization service key with the `ci:run` scope. Use it only where GitHub's OIDC token isn't available. On GitHub, leave it empty. |
| `fail-on-neutral` | `false` | Fail the job when SkillTotal can't gate the change: checks are paused, the plan's CI checks are used up, or the API can't be reached. |
| `sarif-file` | `skilltotal.sarif` | Where the SARIF file is written, relative to the workspace. |

## Outputs

| Output | Value |
|---|---|
| `conclusion` | `success`, `failure` or `neutral`. On a fork's pull request it is `skipped`. |
| `run-id` | The run on SkillTotal. The App's check reads the same run. |
| `details-url` | The run's page on SkillTotal. |
| `sarif-file` | The path of the SARIF file. Empty when no SARIF was written: the add-ons weren't checked, or no run was read. |

## How the job ends

- **Failure:** the policy blocks an add-on in block mode. The job exits 1.
- **Success:** nothing blocks it. This includes warn mode, where blocking add-ons are reported as "would fail". The job exits 0.
- **Neutral:** SkillTotal didn't gate the change because checks are paused, the plan limit was reached, the API couldn't be reached, or the run didn't finish within 5 minutes. The job exits 0 with a warning that says why, or exits 1 when `fail-on-neutral` is `true`. Neutral is never a pass: the App's check shows the same reason.
- **A fork's pull request:** GitHub gives the job no OIDC token there. The Action prints "checked by the SkillTotal App check" and exits 0. The App's check is the gate.

## Network

The Action makes requests to only two places:

- the runner's own OIDC token endpoint (`ACTIONS_ID_TOKEN_REQUEST_URL`, set by GitHub);
- the SkillTotal API (`api-url`). The Action never follows a link to another host.

If you use an egress policy such as `step-security/harden-runner`, allow `api.skilltotal.com:443`.

The Action never prints the token or the key. Its log shows the run's counts, conclusion and link. It never prints add-on names or paths from the repository, since those could contain workflow commands. The job summary and SARIF list each add-on's path, type, verdict and report link, never its file contents.

## More

- [skilltotal.com](https://skilltotal.com): search the public reports, or scan an add-on.
- [Docs](https://skilltotal.com/docs): how SkillTotal reads an add-on and what each verdict means.
- Security issues: security@air.security.

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).
