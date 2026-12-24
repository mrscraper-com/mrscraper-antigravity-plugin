# MrScraper for Google Antigravity

MrScraper connects Google Antigravity to a hosted MCP server that retrieves
public web pages as Markdown, HTML, or screenshots, extracts structured JSON and
brand data, searches the web, and shows account usage. The plugin also includes
three focused skills that help the agent choose the right workflow and preserve
raw page content.

## What this plugin adds

- The hosted Streamable HTTP endpoint at `https://mcp.mrscraper.com/mcp`.
- OAuth 2.1 authentication through Antigravity's MCP client; no credential is
  stored in this repository.
- Three skills: `mrscraper`, `mrscraper-fetch`, and `mrscraper-web-search`.
- A retrieve-first workflow that keeps raw page responses available for
  analysis, verification, and follow-up transformations.

The plugin works in the Antigravity App, the Antigravity CLI (`agy`), and the
Antigravity IDE.

## Requirements

- A current version of [Google Antigravity](https://antigravity.google/download).
- A [MrScraper](https://app.mrscraper.com) account.
- Permission to access and process the target content.

## Install

```bash
agy plugin install https://github.com/mrscraper-com/mrscraper-antigravity-plugin
agy plugin list
```

The CLI installs the plugin in `~/.gemini/config/plugins/mrscraper/`, which the
Antigravity App and the Antigravity IDE also read. Restart them, then confirm
that MrScraper appears under **Plugins** > **Installed**.

Without the CLI, clone this repository and copy the plugin folder:

```bash
git clone --depth 1 https://github.com/mrscraper-com/mrscraper-antigravity-plugin.git
mkdir -p ~/.gemini/config/plugins
cp -R mrscraper-antigravity-plugin/plugins/mrscraper ~/.gemini/config/plugins/
```

To enable it for one project only, copy the folder to
`.agents/plugins/mrscraper/` in that workspace instead.

## Sign in

Antigravity must authorize the hosted MCP server once before the agent can use
its tools. MrScraper supports dynamic client registration, so no client ID or
secret is required.

- **Antigravity App:** open **Plugins** > **Installed**, select MrScraper, and
  choose **Sign in**.
- **Antigravity CLI:** run `/plugin`, expand MrScraper under **Installed**, and
  choose **Sign in**.

Approve access on the MrScraper consent page in your browser. If Antigravity
asks for an authorization code, copy it from the browser and paste it into the
sign-in field. Antigravity stores and refreshes the resulting tokens. Never
paste OAuth tokens or API keys into the chat.

## Try it

```text
Use MrScraper to put every country, capital and population on https://www.scrapethissite.com/pages/simple/ in a table
```

The connection should expose these MCP tools:

| Tool | Description |
| --- | --- |
| `status` | Return the raw account status API response without summarizing, redacting body fields, or adding calculated fields. |
| `scrapeHtml` | Retrieve the raw HTML of a page. Browser rendering is optional. |
| `scrapeMarkdown` | Retrieve a page as clean Markdown. Browser rendering is optional. |
| `getScreenshot` | Capture a base64 PNG screenshot of the full page, the first viewport, or a custom viewport. Browser rendering is always enabled. |
| `scrapeBrand` | Extract a website's colors, typography, logos, and social links as JSON. |
| `scrapeJson` | Extract structured JSON from a page using a natural-language prompt. |
| `webSearch` | Search the web and return titles, URLs, descriptions, and sources. |

Antigravity asks for approval before running MCP tools unless your permission
policy allows them. In the CLI, the skills are also available as slash
commands, such as `/mrscraper:mrscraper-fetch`.

## Retrieve-first routing

When a public URL is already known, the skills direct the agent to retrieve it
with `scrapeMarkdown` or `scrapeHtml` first and treat the raw response as the
source of truth. The agent can read, summarize, compare, or derive structured
output locally without losing details.

For roughly 100 known pages that share a layout, the agent can retrieve pages
concurrently, retain every raw response, and apply one reusable local
extractor.

## Connect the MCP server without the plugin

To add only the MCP server, put this entry in `~/.gemini/config/mcp_config.json`
(all workspaces) or `.agents/mcp_config.json` (one workspace). In the
Antigravity IDE, open it from **…** > **MCP Servers** > **Manage MCP Servers** >
**View raw config**.

```json
{
  "mcpServers": {
    "mrscraper": {
      "serverUrl": "https://mcp.mrscraper.com/mcp",
      "timeoutSeconds": 370
    }
  }
}
```

`timeoutSeconds` matters for slow pages: Antigravity stops a tool call after 180
seconds by default, and MrScraper can wait up to 360.

`agy mcp add mrscraper https://mcp.mrscraper.com/mcp` writes the same entry
without `timeoutSeconds`. Then authenticate with `/mcp` in the CLI, or under
**Plugins** > **Installed** > **MCP Servers** in the Antigravity App.

### API key fallback

Use OAuth whenever possible. If Antigravity cannot complete OAuth, create an
[API key](https://app.mrscraper.com/api-tokens) and send it as a bearer token.
An API key carries full account authority, and Antigravity stores this header
in plain text in `mcp_config.json`, so keep it in your user-level file, never in
a workspace file that is committed.

With the key exported as `MRSCRAPER_API_KEY` in your shell:

```bash
agy mcp add --header "Authorization: Bearer $MRSCRAPER_API_KEY" \
  mrscraper https://mcp.mrscraper.com/mcp
```

Or edit `~/.gemini/config/mcp_config.json` directly:

```json
{
  "mcpServers": {
    "mrscraper": {
      "serverUrl": "https://mcp.mrscraper.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MRSCRAPER_API_KEY"
      }
    }
  }
}
```

If you use the API key fallback, skip the plugin, whose server uses OAuth, and
copy only its skills to `~/.gemini/config/skills/`, which the Antigravity App, the
IDE, and the CLI all read, or to `.agents/skills/` in one workspace:

```bash
mkdir -p ~/.gemini/config/skills
cp -R mrscraper-antigravity-plugin/plugins/mrscraper/skills/* ~/.gemini/config/skills/
```

## Data and permissions

The plugin sends MCP tool inputs, including target URLs and search queries, to
MrScraper's hosted service. Page responses and tool results are
then available to the agent for the requested task. Use it only with public or
otherwise authorized content, and follow the target site's requirements.

Review MrScraper's [MCP documentation](https://docs.mrscraper.com/docs/getting-started/mcp-server),
[Privacy Policy](https://mrscraper.com/privacy-policy), and
[Acceptable Use Policy](https://mrscraper.com/acceptable-use-policy) before use.

## Update or remove

Install it again to get the latest version:

```bash
agy plugin install https://github.com/mrscraper-com/mrscraper-antigravity-plugin
```

Disable or remove it with `agy plugin disable mrscraper` or
`agy plugin uninstall mrscraper`, or from its **⋮** menu under **Plugins** >
**Installed**.

## Support and security

- Product help: [MrScraper MCP documentation](https://docs.mrscraper.com/docs/getting-started/mcp-server)
- Bugs and feature requests: [GitHub Issues](https://github.com/mrscraper-com/mrscraper-antigravity-plugin/issues)
- Account help: [support@mrscraper.com](mailto:support@mrscraper.com)
- Security reports: see [SECURITY.md](SECURITY.md)

## Development

```text
plugins/mrscraper/
├── plugin.json       manifest, shown on the Marketplace card
├── README.md         shown on the Marketplace detail page
├── assets/logo.svg
├── mcp_config.json
└── skills/
```

Validate the plugin before a release:

```bash
agy plugin validate --strict plugins/mrscraper
```

The skills are copied from the MrScraper Claude plugin, except that they
describe `webSearch` without "ranked results". Record
user-visible changes in [CHANGELOG.md](CHANGELOG.md) and use
[PUBLISHING.md](PUBLISHING.md) for the release and Antigravity Marketplace
submission checklist.

## License

[MIT](LICENSE)
