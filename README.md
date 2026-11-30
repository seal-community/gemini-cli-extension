# Seal Security for Gemini CLI and Antigravity

**Trusted open source for the AI era.** Open source. Signed, sealed, delivered.

[Seal Security](https://www.seal.security) fixes the exact open-source versions you run. A sealed version is your exact version plus the security patch: the upstream fix, backported to your version and verified against it. No migration, no code changes, no engineering time. Fix vulnerabilities now, and upgrade whenever it fits your roadmap.

AI coding agents struggle with breaking upgrades. With this extension, Gemini CLI and Antigravity get the sealed version instead of bumping dependencies and breaking builds. It connects them to Seal's MCP server and adds a skill and a rule that tell the agent how to use it.

## What you can do

Without a Seal account:

- Check a lockfile or exact package versions for known vulnerabilities and their CVE IDs.
- Find sealed versions and see which vulnerabilities each one fixes.
- Search Seal's documentation for remediation approaches, coverage and setup.

With a Seal account, you can also:

- List your projects and their vulnerable packages.
- Request fixes for eligible versions that have no sealed version yet.
- Manage sealing rules, scan GitHub repositories, open pull requests that pin sealed versions, and create reports.

Supported package managers include npm, PyPI, Maven, NuGet, Go, RubyGems and Composer.

## Install

In Antigravity CLI:

```bash
agy plugin install https://github.com/seal-community/gemini-cli-extension
```

In Gemini CLI:

```bash
gemini extensions install https://github.com/seal-community/gemini-cli-extension
```

Restart Gemini CLI, then run `/mcp list` to check that `seal-security` is connected.

## Try it

Ask the agent to check this project's dependencies with Seal, or try:

- "Our scanner flagged log4j-core 2.14.1, but we can't risk a major-version upgrade before our change freeze. Can we patch it in place?"
- "Find security fixes for requests==2.25.1, urllib3==1.26.4 and jinja2==2.11.2 without disruptive upgrades."
- "We're stuck on AngularJS 1.8.3, which is end of life. What are our options besides rewriting the front end?"
- "Find backported security fixes for the legacy and transitive dependencies in this lockfile."
- "How has our open-source vulnerability backlog in Seal changed over the last 30 days?" (needs sign-in)

## Signing in

The extension connects to `https://mcp.sealsecurity.io/mcp/gemini`. Package lookups and documentation search work without signing in. To use your organization's data, sign in with the same account you use for the Seal app:

- In Antigravity, open `/plugin`, expand **seal-security** under Installed and choose **Sign in**.
- In Gemini CLI, run `/mcp auth seal-security`.

Either opens Seal's sign-in page in your browser.

## What's in this extension

| Path | Purpose |
|---|---|
| `.antigravity-plugin/plugin.json` | Antigravity plugin manifest |
| `mcp_config.json` | Seal's MCP server for Antigravity |
| `gemini-extension.json` | Gemini CLI extension manifest with Seal's MCP server |
| `rules/seal-security.md` | When to use Seal and how to sign in (a rule in Antigravity, the context file in Gemini CLI) |
| `skills/check-dependencies/SKILL.md` | How the agent checks dependencies, pins sealed versions and requests fixes |
| `assets/logo.svg` | Logo |

## Support

- Documentation: https://docs.sealsecurity.io
- Contact: https://www.seal.security/company/contact
- Privacy policy: https://www.seal.security/privacy-policy
- Terms of use: https://www.seal.security/terms-of-use

## License

[MIT](LICENSE)
