---
title: "Fix Dependabot Vulnerabilities Across Languages with AI"
slug: fix-dependabot-alerts
description: "Read live Dependabot alerts, extract patched versions, trace transitive dependencies, and generate language-specific fix plans for Java and JavaScript/TypeScript projects."
skills: [dependabot-fixer]
category: development
tags: [dependabot, vulnerabilities, dependencies, java, npm, security]
---

# Fix Dependabot Vulnerabilities Across Languages with AI

## The Problem

A backend team's Spring Boot service has 47 open Dependabot alerts. The security
team flags them every quarter, but nobody has time to triage: which alerts are
critical, which packages need upgrading, and — hardest of all — which
*transitive* dependency pulls in a vulnerable library nobody declared directly.
Last quarter, a critical CVE in a transitive JSON library sat for six weeks
because the team only looked at direct dependencies in `pom.xml` and never found
the real path through the tree.

Meanwhile, the frontend team's React app has an `npm audit` backlog: a vulnerable
`lodash` copy buried three levels deep under an old utility package. Bumping
`lodash` in `package.json` does nothing because the old utility keeps pulling its
own copy. Each alert needs the same three questions answered: what is the fix
version, where does the vulnerable package live in the tree, and what exactly do
I edit to fix it?

## The Solution

Using the **dependabot-fixer** skill, the agent reads live Dependabot alerts
from the GitHub REST API (`GET /repos/{owner}/{repo}/dependabot/alerts`),
extracts each advisory's `ghsa_id`, `cve_id`, vulnerable version range, and
`first_patched_version`, then traces the vulnerable package through the language
dependency tree — `mvn dependency:tree` for Maven, `gradle dependencies` for
Gradle, `npm ls --all` for npm (Angular, React, and any JavaScript/TypeScript
project). It emits a per-language fix plan with the exact manifest edit
(`pom.xml`, `build.gradle(.kts)`, or `package.json` plus `overrides`) and the
verification commands to run, and optionally opens a draft pull request through
`gh`. Everything is reviewable; nothing is auto-committed.

## Step-by-Step Walkthrough

### Step 1: Fetch the open Dependabot alerts

```text
List all open Dependabot alerts for our repo with the GitHub REST API. Show
ghsa_id, cve_id, package name, vulnerable version range, and first patched
version for each one.
```

The agent calls:

```bash
curl -s -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Api-Version: 2026-03-10" \
  "https://api.github.com/repos/OWNER/REPO/dependabot/alerts?state=open&per_page=100"
```

It parses each alert's `security_advisory` (`ghsa_id`, `cve_id`, `summary`,
`description`) and `security_vulnerability` (`package.name`,
`vulnerable_version_range`, `first_patched_version.identifier`). Alerts without
a `first_patched_version` are flagged "no fix available" and set aside.

### Step 2: Trace each vulnerable package through the dependency tree

```text
For every vulnerable package, find which declared dependency pulls it in — we
need the transitive path, not just the package name.
```

- **Java Maven:** `mvn dependency:tree -DoutputFile=dependency-tree.txt`, then
  `mvn dependency:tree -Dincludes=groupId:artifactId` for each vulnerable
  package.
- **Java Gradle:** `gradle dependencies --configuration implementation` and
  `compileClasspath`.
- **JavaScript/TypeScript (npm, Angular, React):** `npm ls <pkg> --all` and
  `npm audit --json` (the `via` array shows the tree path).

This turns "esapi is vulnerable" into "esapi 2.2.0 is pulled in by
legacy-web 1.0.0, which we declare directly in pom.xml" — so the fix target is
clear.

### Step 3: Generate the fix plan

```text
Produce a fix plan: advisory → package → current version → fixed version → file
to edit → exact command. Separate Java and JavaScript findings.
```

The agent outputs a table like:

| Advisory | Package | Ecosystem | Vulnerable | Fixed | Fix target | File |
|----------|---------|-----------|------------|-------|------------|------|
| GHSA-aaaa | esapi | maven | <2.3.0 | 2.3.0 | legacy-web → esapi | pom.xml |
| GHSA-bbbb | lodash | npm | <4.17.21 | 4.17.21 | overrides (some-old-utils → lodash) | package.json |

And the ready-to-run commands:

- Maven: edit `pom.xml` to bump `legacy-web` or add a `<dependencyManagement>`
  pin for `esapi 2.3.0`, then `mvn dependency:tree -Dincludes=org.owasp:esapi`
  and `mvn test -q`.
- npm: add `"overrides": { "lodash": "4.17.21" }` to `package.json`, then
  `npm install`, `npm ls lodash --all`, `npm audit --production`, `npm run build`,
  and the test suite.

### Step 4: Apply, verify, and open a draft PR

```text
Apply the Maven fix to pom.xml, run mvn test, then open a draft PR with gh.
```

The agent edits the manifest, runs the language verification commands, and — if
`gh` is authenticated — creates a branch and a draft PR:

```bash
git checkout -b fix/dependabot-ghsa-aaaa
git add pom.xml
git commit -m "fix(deps): remediate GHSA-aaaa by updating esapi to 2.3.0"
gh pr create --title "fix(deps): remediate GHSA-aaaa" --body "Dependabot alert remediation." --draft
```

The draft PR is reviewed, CI runs, and only then is it merged.

## Real-World Example

Maya leads the platform team at a fintech. Their Java service has 47 open
Dependabot alerts across Maven and npm (the React admin dashboard lives in the
same monorepo). Monday she runs the dependabot-fixer skill. It fetches all 47
alerts, finds 9 are critical/high, traces each vulnerable package through the
trees, and produces a fix plan: 4 Maven `pom.xml` edits and 3 npm `overrides`.
Tuesday she applies the fixes, `mvn test` and `npm run build` plus tests go
green, and she opens 7 draft PRs. Wednesday the PRs are reviewed and merged. By
Thursday the security team's quarterly flag is cleared before it is even raised,
and the team sets a monthly cron to re-run the skill so alerts never pile up
again.

## Related Skills

- [dependabot-fixer](../skills/dependabot-fixer/) — reads alerts, extracts fix
  versions, traces transitive dependencies, and emits per-language fix plans
- [security-audit](../skills/security-audit/) — broader OWASP, secrets, and SAST
  scanning to pair with dependency remediation
