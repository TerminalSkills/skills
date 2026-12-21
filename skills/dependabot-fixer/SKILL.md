---
name: dependabot-fixer
description: >-
  Read live Dependabot alerts from a repository, extract each advisory's fixed
  version, and let an AI agent inspect the repo's manifest files to propose a
  language-agnostic fix plan covering transitive dependencies. Use when someone
  asks to "fix Dependabot alerts", "remediate Dependabot vulnerabilities",
  "update vulnerable dependencies", "Dependabot fixer", or "transitive
  dependency fix". Works for any language (Java, JavaScript/TypeScript including
  Angular and React, Python, Go, Ruby, .NET, Rust, PHP).
license: Apache-2.0
compatibility: "Requires a GitHub personal access token with the security_events scope (public_repo is enough for public repositories). Works on macOS, Linux, and Windows (WSL)."
metadata:
  author: mgupt1802
  version: "1.0.0"
  category: development
  tags: "dependabot, vulnerabilities, dependency, security, transitive, java, javascript, python, go"
---

# Dependabot Fixer

## Overview

Dependabot opens alerts when a dependency in your repository has a known
vulnerability (GHSA or CVE). The alerts API tells you which package is
vulnerable, its version range, and the first patched version — but it does
**not** list transitive dependencies, and it does not apply fixes. This skill
closes that gap: it reads live Dependabot alerts for a repo, extracts each
advisory's fix version, then has an AI agent inspect the repo's manifest files
(`pom.xml`, `package.json`, `build.gradle`, `Cargo.toml`, `requirements.txt`,
etc.) and propose a per-language fix plan including how to handle transitive
dependencies. Every change stays reviewable — the skill plans fixes and
optionally opens a draft PR; it never auto-commits dependency changes.

## Instructions

### Prerequisites

1. **GitHub token** — classic PAT or fine-grained token with the `security_events`
   scope (`public_repo` is enough for public repos). Never paste it into a
   prompt; pass it through the `GITHUB_TOKEN` environment variable.
2. **Repository** — read access to the target repo (`owner/repo`).

### Step 1: Fetch open Dependabot alerts

```bash
curl -s -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Api-Version: 2026-03-10" \
  "https://api.github.com/repos/OWNER/REPO/dependabot/alerts?state=open&per_page=100"
```

- Add `&severity=critical` or `&severity=high` to triage the most dangerous
  alerts first; page past 100 with the `Link` header cursor.
- Each alert carries `security_advisory` (`ghsa_id`, `cve_id`, `summary`,
  `description`) and `security_vulnerability` (`package.name`,
  `vulnerable_version_range`, `first_patched_version.identifier`).

### Step 2: Extract the fix for each alert

Record these fields per alert:

| Field | Source |
|-------|--------|
| Advisory | `security_advisory.ghsa_id` (and `cve_id` if present) |
| Package | `security_vulnerability.package.name` |
| Ecosystem | `security_vulnerability.package.ecosystem` (maven, npm, pip, …) |
| Vulnerable range | `security_vulnerability.vulnerable_version_range` |
| Fixed version | `security_vulnerability.first_patched_version.identifier` |

If `first_patched_version` is missing, Dependabot has not published a fix yet —
flag the advisory "no patched version" and move on.

### Step 3: Let the AI propose the fix per language

Feed each alert (advisory, package, ecosystem, vulnerable range, fixed version)
plus the repo's manifest files to the AI agent:

```text
Here are open Dependabot alerts for our repo:
<GHSA/CVE, package, ecosystem, vulnerable range, fixed version per alert>

Inspect our repository's manifest and lockfiles (pom.xml, package.json,
build.gradle(.kts), Cargo.toml, requirements.txt, pyproject.toml, etc.) and
the dependency tree. For each alert:

1. State which file declares the vulnerable package, and whether it is direct
   or transitive (what pulls it in).
2. Propose the exact fix: version bump, overrides/resolutions, dependency
   management pin, or replacement.
3. Give the ready-to-run commands to apply and verify it (mvn, gradle, npm,
   pip, cargo, dotnet, etc. — whatever this repo uses).
4. Note any breaking-change risk and required code adjustments.

Do not auto-commit anything. Output a reviewable fix plan.
```

The AI reads the actual manifest files in the working tree, so it handles any
language and correctly traces transitive dependencies without hardcoded CLI
commands.

### Step 4: Review and apply the fix plan

The AI produces a fix-plan table like:

| Advisory | Package | Ecosystem | Vulnerable | Fixed | Fix target | File |
|----------|---------|-----------|------------|-------|------------|------|
| GHSA-aaaa | esapi | maven | <2.3.0 | 2.3.0 | legacy-web → esapi | pom.xml |
| GHSA-bbbb | lodash | npm | <4.17.21 | 4.17.21 | overrides | package.json |

Review each row, then apply the proposed manifest edits and run the suggested
verification commands. For npm, commit `package-lock.json` (or `yarn.lock`)
alongside `package.json` so fixed versions are reproducible.

### Step 5: Open a draft PR (optional, requires `gh`)

```bash
git checkout -b fix/dependabot-ghsa-xxxx
# apply the file edits from Step 4
git add pom.xml   # or package.json + lockfile, build.gradle, etc.
git commit -m "fix(deps): remediate GHSA-xxxx by updating vulnerable-pkg to X.Y.Z"
gh pr create --title "fix(deps): remediate GHSA-xxxx" --body "Dependabot alert remediation." --draft
```

Review the draft PR, run CI, merge when green. Never merge a dependency change
without running the project's tests.

## Examples

### Example 1: Java Maven project with a transitive vulnerability

**User request:** "Our Maven project has a Dependabot alert for
org.owasp:esapi (GHSA-xxxx, vulnerable < 2.3.0, fixed in 2.3.0). esapi is a
transitive dependency — fix it."

**Actions taken:**

1. Fetched open alerts via the GitHub REST API (`state=open`).
2. Advisory: package `org.owasp:esapi`, vulnerable range `<2.3.0`, fixed
   version `2.3.0`.
3. Fed the alert plus `pom.xml` and the dependency tree to the AI; it identified
   `legacy-web` as the declared dependency pulling in `esapi`.
4. AI proposed bumping `legacy-web` `1.0.0` → `1.1.0` (which depends on
   `esapi 2.3.0`) or adding a `<dependencyManagement>` pin for `esapi 2.3.0`.
5. Applied the `pom.xml` edit, ran `mvn test -q`, confirmed `esapi` resolves to
   2.3.0 everywhere.

**Result:** `pom.xml` edit ready to commit on a branch and open as a draft PR.

### Example 2: React (npm) project with a transitive vulnerability

**User request:** "Fix the `lodash` Dependabot alert in our React app — vulnerable
below 4.17.21, fixed in 4.17.21."

**Actions taken:**

1. Fetched open Dependabot alerts (`ecosystem=npm`).
2. Advisory: package `lodash`, vulnerable range `<4.17.21`, fixed version
   `4.17.21`.
3. Fed the alert plus `package.json` and `package-lock.json` to the AI; it found
   `lodash` as a transitive dependency of `some-old-utils`.
4. AI proposed an `overrides` entry in `package.json` to force `lodash 4.17.21`
   across the tree without breaking `some-old-utils`.
5. Ran `npm install`, `npm ls lodash --all` (every copy now 4.17.21),
   `npm audit --production`, `npm run build`, and the test suite.

**Result:** `lodash` pinned to 4.17.21 via `overrides`; build and tests green,
ready for a draft PR.

## Guidelines

- **Read-only by default.** Steps 1–3 only read from GitHub and your local
  repository; Step 4 edits files; Step 5 only creates a branch and draft PR when
  you run `gh`. Nothing is auto-committed or force-pushed.
- **Never paste tokens.** Pass `GITHUB_TOKEN` through the environment or `gh`.
  A classic PAT needs `security_events`; `public_repo` suffices for public repos.
- **AI proposes, you decide.** The AI reads your manifests and suggests fixes,
  but you review every edit before committing.
- **No patched version is a real outcome.** If `first_patched_version` is absent,
  record "no fix available" and consider removing or replacing the package.
- **Test after every change.** Run the project's test suite and build before
  opening a PR (Java: `mvn test`/`gradle test`; npm: `npm run build` + tests;
  Python: `pytest`; Go: `go test`, etc.).
- **Scope first, then expand.** The skill is language-agnostic by design — it
  works wherever the AI can read the manifest files. Start with your repo's
  primary language and add others as you go.

### Common pitfalls

- **"Fixed version not showing":** the alert has no `first_patched_version` yet.
  Treat it as unfixable for now and track it.
- **"AI picked the wrong fix target:** verify the AI's transitive-dependency
  analysis against your lockfile before committing.
- **"Build broke after the bump":** the fixed version may introduce a minor API
  change. Check the package's changelog and adjust imports or config before
  committing.

### Production checklist

- [ ] All `open` Dependabot alerts fetched (paged past 100 if needed)
- [ ] Each alert has a recorded GHSA/CVE, package, ecosystem, vulnerable range, and fix version
- [ ] AI proposed the fix target (direct vs transitive) and file to edit
- [ ] Fix applied to manifest (+ lockfile for npm)
- [ ] Project tests and build pass after the change
- [ ] Fix committed on a branch and opened as a draft PR; CI green before merge

## References

- GitHub REST API — Dependabot alerts: https://docs.github.com/en/rest/dependabot/alerts
- Agent Skills specification: https://agentskills.io/specification
- Terminal Skills — publish a skill: https://terminalskills.io/publish-skill
