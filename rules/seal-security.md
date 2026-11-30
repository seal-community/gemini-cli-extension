---
trigger: always_on
---

# Seal Security

The `seal-security` MCP server connects you to Seal Security. Seal fixes the exact open-source versions a project runs: a sealed version is the same upstream release with the upstream security fix backported to it and verified, so the project gets the fix without a major-version upgrade.

When the user asks about vulnerabilities or CVEs in the project's open-source dependencies, a scanner flagged a package, or an upgrade is blocked, activate the `check-dependencies` skill and follow it. Do not use Seal for bugs in the project's own code or for closed-source commercial software.

Package lookups (`check_package_versions`, `get_package_details`) and documentation search (`docs_*`) work without signing in. Other tools use the user's Seal organization data and need sign-in: if one fails because the user is not signed in, ask them to sign in to the `seal-security` MCP server and then retry. In Gemini CLI they run `/mcp auth seal-security`; in Antigravity they open `/plugin`, expand seal-security under Installed and choose Sign in.
