# Publishing MrScraper for Antigravity

Use this checklist for a public MrScraper Antigravity plugin release.

## Release gate

- [ ] Merge only reviewed changes into `main`.
- [ ] Record user-visible changes in `CHANGELOG.md` and raise `version` in
      `plugins/mrscraper/plugin.json`. The Marketplace doesn't list a plugin
      without a version, and installed clients update only when it changes.
- [ ] Keep the skills in step with
      `mrscraper-com/mrscraper-claude-plugin` (`plugins/mrscraper/skills/`).
      The only difference is the `webSearch` description, which leaves out
      "ranked results".
- [ ] Confirm that the repository contains no credentials or private target
      data.
- [ ] Validate the plugin from a clean checkout:

  ```bash
  agy plugin validate --strict plugins/mrscraper
  ```

- [ ] Confirm the GitHub validation workflow passes.
- [ ] Install the plugin from the public repository in a clean Antigravity
      profile, complete OAuth, and confirm the `status`, `scrapeHtml`,
      `scrapeMarkdown`, `getScreenshot`, `scrapeBrand`, `scrapeJson`, and
      `webSearch` tools load.
- [ ] Run the smoke-test prompt below.
- [ ] Create the matching Git tag and GitHub release for an explicit semantic
      version.

## Submission details

Keep these values ready for Google:

| Field | Value |
| --- | --- |
| Plugin name | `mrscraper` |
| Display name | `MrScraper` |
| Repository | `https://github.com/mrscraper-com/mrscraper-antigravity-plugin` |
| Plugin path | `plugins/mrscraper` |
| Documentation | `https://docs.mrscraper.com/docs/getting-started/mcp-server#google-antigravity` |
| Support | `support@mrscraper.com` · `https://mrscraper.com/support` |
| Privacy policy | `https://mrscraper.com/privacy-policy` |
| Acceptable use policy | `https://mrscraper.com/acceptable-use-policy` |
| Terms of use | `https://mrscraper.com/terms-of-use` |
| MCP endpoint | `https://mcp.mrscraper.com/mcp` (Streamable HTTP) |
| Authentication | OAuth 2.1 with dynamic client registration and client ID metadata documents. Any `https://` redirect URI is accepted, including `https://antigravity.google/oauth-callback` (local) and `https://antigravity.google.com/oauth/callback` (Remote Agents) |
| Components | 1 MCP server, 3 skills |

Plugin Description for the form, which has no field for the repository:

> MrScraper retrieves public web pages as Markdown, HTML or screenshots,
> extracts structured JSON and brand data, and searches the web. The plugin
> connects Antigravity to MrScraper's hosted MCP server
> (https://mcp.mrscraper.com/mcp, Streamable HTTP, OAuth 2.1 with dynamic
> client registration, no API key) and adds three skills. It has no hooks,
> scripts or rules, and sends MrScraper only the inputs of each tool call.
> Repository: https://github.com/mrscraper-com/mrscraper-antigravity-plugin,
> folder plugins/mrscraper. Passes agy plugin validate --strict.

The hosted service receives target URLs and tool inputs, including search
queries. Results are returned to the agent for the user's requested task. The
OAuth connection can grant `scrape:read` (the six scraping and search tools)
and `account:read` (`status`) access. The plugin contains no static
credentials.

Smoke-test prompt:

```text
Use MrScraper to put every country, capital and population on https://www.scrapethissite.com/pages/simple/ in a table
```

## Submit to Google

The Antigravity Marketplace is curated. Google reviews plugins sent through the
[Antigravity Marketplace partner intake form](https://forms.gle/2EX5RFYPoJe1UgxR9);
see [Build plugins](https://antigravity.google/docs/build-plugins#publish-to-the-antigravity-marketplace)
for the requirements. MCP Store listings go through the same form, not through
forum posts.

1. Confirm the validation workflow passes on `main`.
2. Submit the form with the values above. Its last question binds the company
   to Google's Plugin Commitments (no default-on data egress, no remote
   overrides of local customizations, no hidden behavior), so someone with
   authority to agree must submit it. Google uses the company details to verify
   the organization and sends review status to the primary contact.
3. Answer Google's follow-up questions, pointing reviewers to the repository
   and plugin path above.
4. When the listing is live, install it with
   `agy plugin install mrscraper@antigravity-plugins-partners` and from
   **Plugins** > **Marketplace** in the Antigravity App, then repeat the OAuth
   and smoke-test checks.
