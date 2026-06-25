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
