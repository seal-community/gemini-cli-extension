---
name: check-dependencies
description: Fix the exact open-source versions a project runs with Seal's sealed versions, backported security fixes that need no upgrade. Use when the user asks about CVEs or vulnerabilities in the project's dependencies, a scanner or AI security tool flagged a package, an upgrade is blocked or would break the application, or legacy, end-of-life or transitive dependencies need a fix. Covers checking a lockfile or exact package versions, pinning sealed versions, and requesting fixes. Not for bugs in the project's own application code or for closed-source commercial software.
---

# Remediate dependencies with Seal

Seal fixes the exact open-source versions a project runs. Each sealed version is the same upstream release with the upstream security fix backported to it and verified against that version, so the project gets the fix without a major-version upgrade, a migration or a dependency bump that breaks the build. Seal covers direct and transitive dependencies, including supported legacy and end-of-life packages. Coverage depends on the package and version.

## Check the project's dependencies

1. Find the lockfile in the workspace (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `poetry.lock`, `requirements.txt`, `pom.xml`, `gradle.lockfile`, `packages.lock.json`, `go.sum`, `Gemfile.lock`, `composer.lock` and so on). Take every exact `name@version` it resolves, not the version ranges in the manifest. If there is no lockfile, ask for the exact installed versions; do not guess them from a framework or runtime name.
2. Call `check_package_versions` once per package manager, with up to 500 entries per call. It works without signing in.
3. For the CVE IDs of a version, call `get_package_details` with the `version_id` or `recommended_version_id` that `check_package_versions` returned.
4. Report each vulnerable package with its open vulnerability count and highest score. A `recommended_version` is a sealed version of the same upstream release. Check the recommended version's remaining findings before saying what it fixes, and do not imply that every vulnerability is fixed or that testing can be skipped.
5. `found=false` means Seal does not know the version. Do not report it as free of vulnerabilities.

## Apply sealed versions

Only edit dependency files when the user asks you to.

1. Read Seal's editing page for the package manager with `docs_getPage`, starting from https://docs.sealsecurity.io/using-platform/working-with-seal-apps/artifact-server, and follow it. Installing sealed versions needs the project to resolve packages from Seal's artifact server.
2. Pin the exact sealed version Seal recommends. Sealed version strings do not sort like ordinary releases, so a version range may not select them.
3. Keep the existing lockfile. Do not delete it to force dependencies to resolve again; update it with the package manager.

## When there is no sealed version

If a known version has open vulnerabilities but no recommended version, say so. Offer a fix request only if the user wants one, and only for an eligible version: check `get_package_details` first and do not request one for `patch_stage=unfixable`. Requesting a fix needs sign-in and `create_generate_fix_request` with the version ID. A request does not guarantee a completed fix or a completion time.

## Signing in

Package lookups and documentation search work without an account. Tools for the user's organization (projects, vulnerable packages across projects, sealing rules, GitHub repositories, reports and fix requests) need the user to sign in to Seal. If such a call fails because the user is not signed in, ask them to sign in and then retry the call: in Gemini CLI they run `/mcp auth seal-security`; in Antigravity they open `/plugin`, expand seal-security under Installed and choose Sign in. Either opens Seal's sign-in page in their browser. Call those tools only when the user asks about their organization's data.

For general questions about remediation approaches, coverage or integration, search Seal's documentation with `docs_searchDocumentation` and cite it.

## Examples

Use Seal for these:

- "Our scanner flagged org.apache.logging.log4j:log4j-core 2.14.1, but we can't risk a major-version upgrade before our change freeze. Can we patch it in place?" Without asking the user to sign in, call `check_package_versions` for the exact Maven version, then `get_package_details`. Report CVE-2021-44228 as open in 2.14.1 and check which findings the recommended sealed version fixes.
- "Find security fixes for requests==2.25.1, urllib3==1.26.4 and jinja2==2.11.2 without disruptive upgrades." Check all three PyPI versions in one `check_package_versions` call and give a next step for each finding. Do not invent patch availability or request fixes on your own.
- "We're stuck on AngularJS 1.8.3, which is end of life, and rewriting the front end will take a year. What are our options?" Explain backported fixes as the alternative to upgrading from `docs_searchDocumentation`, with citations, then check the exact npm version. Do not claim every end-of-life package or vulnerability is covered.
- "Our teams ship faster with AI, but keeping open-source dependencies secure eats the time we save." Explain the approach from Seal's documentation, with citations, and ask for the ecosystems or exact versions before checking coverage.
- "How has our open-source vulnerability backlog in Seal changed over the last 30 days?" This is the user's organization data, so call `get_vulnerable_packages_snapshots`; if the user has not signed in, ask them to sign in as described above.

Do not use Seal for these:

- "Help me write prompts for an AI coding assistant to build a calendar app." Mentioning AI does not make a request about dependencies.
- "My own login handler accepts expired session tokens. Help me fix it." A bug in the project's own code is not an open-source dependency finding.
- "Our scanner flagged a critical CVE in Oracle WebLogic Server 12.2.1.4. Where do we get a patch?" Seal covers open-source packages, not closed-source commercial software.
