# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for the **bunkerity** organization.
One dependency-update policy, defined once in [`default.json`](./default.json), extended across every repo.

## Usage

Add a `renovate.json` to any repo:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>bunkerity/renovate-config"]
}
```

Renovate resolves `github>bunkerity/renovate-config` to `default.json` on this repo's default branch.
Repos layer their own `packageRules`, `customManagers`, `enabledManagers`, etc. on top.

## What the preset encodes

- **`config:best-practices`** — Renovate's hardened baseline. It pulls in `config:recommended`
  plus Docker digest pinning (`docker:pinDigests`), **GitHub Action SHA pinning**
  (`helpers:pinGitHubActionDigests`), dev-dependency pinning, config migration, abandonment
  flagging, a 3-day npm cooldown (`security:minimumReleaseAgeNpm`), and weekly lock-file
  maintenance.
- **Supply-chain cooldown** — `minimumReleaseAge: "7 days"` + `internalChecksFilter: "strict"`
  extends the release-age delay to **every** ecosystem (best-practices only covers npm). Renovate
  holds an update until the release is 7 days old, giving registries/scanners time to catch a
  compromised or yanked release before it reaches a PR.
- **Vulnerability fixes** — `osvVulnerabilityAlerts: true` (OSV database; covers the `go`,
  `npm`, `pypi`, … datasources and flags malicious packages) and `vulnerabilityAlerts` labeled
  `security`. Security PRs deliberately **bypass the cooldown**: Renovate's `vulnerabilityAlerts`
  default runs with `minimumReleaseAge: null` and `prCreation: "immediate"`, and that block merges
  over the global cooldown via the highest-precedence `force` layer. **Do not** add a
  `minimumReleaseAge` (or a `schedule`) inside the `vulnerabilityAlerts` block — it would silently
  delay CVE fixes.
- **Review discipline** — `automerge` and `platformAutomerge` are **off**; every update is
  reviewed. **Major** updates additionally wait for manual approval via the Dependency Dashboard.
- **Hygiene** — Dependency Dashboard, `separateMajorMinor`, consistent labels
  (`renovate`, `go`, `github-actions`, `major`, `security`), `Etc/UTC` schedule timezone, and a
  weekly batch for GitHub Actions PRs.

## Ecosystem rules

Python, Docker, Helm, npm and Terraform each get a label on every update and one weekly group for
their non-major updates (Monday, before 9am UTC, like GitHub Actions). Go has a label but no group,
and GitHub Actions keeps its own rules (see the last two rows).

The weekly ecosystem groups never take majors. A major keeps its own branch, the `major` label and the
Dependency Dashboard approval. Renovate's own monorepo groups, from `config:recommended`, still bundle
packages that release together (for example `react` with `react-dom`), so one dashboard approval covers
that monorepo's major. GitHub Actions majors share one branch, `renovate/major-github-actions`.

| Ecosystem | Managers | Label | Group |
| --- | --- | --- | --- |
| Python | `pip_requirements`, `pip-compile`, `pep621`, `pip_setup`, `poetry`, `pipenv`, `setup-cfg`, `pep723` | `python` | `python` |
| Docker | `dockerfile`, `docker-compose`, `helm-values`, `kubernetes`, `devcontainer` | `docker` | `docker` |
| Helm charts | `helmv3`, `helm-requirements`, `helmfile` | `helm` | `helm` |
| npm | `npm` | `npm` | `npm` |
| Terraform | `terraform` | `terraform` | `terraform` |
| GitHub Actions | `github-actions` | `github-actions` | `github-actions` (all update types) |
| Go | `gomod` | `go` | none, `go mod tidy` runs after each update |

- Renovate has no manager named `uv`. `uv.lock` is handled by `pep621`, and `uv pip compile` locks by `pip-compile`.
- The Docker rules match the `docker` datasource only. The Node, Go, Python and Ruby versions that the `devcontainer` manager reads from other datasources get neither the `docker` label nor the Docker group.
- The group covers `minor`, `patch` and `digest` updates. Pin updates (`pin`, `pinDigest`) keep Renovate's own `Pin Dependencies` PR.
- The group schedule never applies to security PRs. Renovate merges `vulnerabilityAlerts` (default `schedule: []`, `minimumReleaseAge: null`, `prCreation: "immediate"`) over the matched package rules, so a security PR ignores the group, the schedule and the cooldown.
- `config:best-practices` lowers the npm cooldown to 3 days. A rule restores 7 days for npm major, minor and patch updates.
- A rule in a repo's own `renovate.json` comes after the preset's. If it matches the same dependency and sets no `groupName`, the dependency stays in the preset group. Reset it with `"groupName": null` to keep one dependency out of a group (`bunkerweb-mcp` does this for `mcp`), or set another `groupName`.

## Locking Python with `uv pip compile`

Renovate's `pip-compile` manager also updates `uv pip compile` locks, with these conditions:

- It has no default file pattern. Set `managerFilePatterns` in the repo's `renovate.json`, for example
  `"pip-compile": { "managerFilePatterns": ["/^requirements(-[a-z]+)?\\.txt$/"] }`.
- It does not resolve anything itself. It reads the command from the lock's header and runs it again with a newer version.
- It accepts only the `--option=value` form, so write `--python-version=3.11` and `--constraint=requirements.txt`.
- The output must be `--output-file=<lock>`. The short `-o` is rejected, and so is any option whose argument follows a space.
  Renovate throws on the header, and the lock gets no update, if one is wrong. Regenerate the lock once with the new form.
- `--universal` and `--generate-hashes` are fine.
- uv's header has no Python version line, so set `constraints.python` too.
- Set `constraints.uv` to the uv the repo pins (for example in `requirements-build.in`), so Renovate runs the same uv that wrote the locks.
  A `customManagers` regex entry on `renovate.json` can track that value as the PyPI package `uv`.

## Running it

This org uses the **hosted Mend Renovate GitHub App** (`github.com/apps/renovate`). No tokens or
workflow files are needed — install the app on the org and commit a `renovate.json`.

## If you ever self-host

Self-hosted Renovate executes code from monitored repos under the bot's user context (manager
commands, `postUpgradeTasks`), so it is an inherent **remote-code-execution** surface. If you move
off the hosted app, keep these defaults:

- Only point the bot at **trusted** repos — Renovate treats a malicious monitored repo as an
  accepted insider risk and will not issue CVEs for it.
- Keep `allowedCommands` **empty** (deny-by-default); scope each regex narrowly if you must enable one.
- Keep `allowShellExecutorForPostUpgradeCommands: false` and `exposeAllEnv: false`
  (prefer granular `customEnvVariables`).
- Restrict `enabledManagers` to the managers a repo actually uses — several managers had
  command-injection advisories in 2026; disabling a manager removes its code path.
- Use a **least-privilege** credential (fine-grained PAT or GitHub App), never an admin PAT.
- Pin the Renovate runner image to a digest.

## Validate

```shell
npx --yes --package renovate renovate-config-validator default.json
```

CI runs the same check with `--strict --no-global` (both files read as repository configs, the way the
hosted app reads them) on `default.json` and `renovate.json` for every pull request and every push to
`main` ([`validate.yml`](./.github/workflows/validate.yml)). It pins an exact Renovate
release, and a `customManagers` entry in this repo's `renovate.json` keeps that pin current.
