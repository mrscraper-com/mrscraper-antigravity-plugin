# MrScraper

Read and extract public web pages from Antigravity: a page as Markdown, HTML or
a screenshot, structured JSON from a prompt, a website's brand colors and logos,
and web search.

## Before you start

- You need a [MrScraper](https://app.mrscraper.com) account. Tool calls use your
  plan's tokens.
- After installing, sign in once: open **Plugins** > **Installed**, select
  MrScraper and choose **Sign in**. In the CLI, open `/plugin` instead.
  MrScraper uses OAuth, so there is no API key to copy.

## Tools

| Tool | What it does |
| --- | --- |
| `scrapeMarkdown` | Retrieves a page as clean Markdown. |
| `scrapeHtml` | Retrieves a page's raw HTML. |
| `getScreenshot` | Captures the full page, the first viewport or a custom size as a PNG. |
| `scrapeJson` | Extracts structured JSON from a page using a natural-language prompt. |
| `scrapeBrand` | Extracts a website's colors, typography, logos and social links as JSON. |
| `webSearch` | Searches the web and returns titles, URLs, descriptions and sources. |
| `status` | Shows your plan, token usage and remaining tokens. |

## Example workflows

- **Turn a page into data:** "Extract the plans, prices and limits from
  https://mrscraper.com/pricing as JSON."
- **Collect many similar pages:** "Read these 20 product pages and save the
  name, price and stock of each one to products.csv."
- **Research a topic:** "Search the web for WebGPU browser support, read the
  three best sources and summarize them with links."
- **Match a brand:** "Get the colors and fonts of https://www.python.org and
  add them to our theme file."

## Skills

- `mrscraper` checks the connection, picks the right tool and reads account
  usage.
- `mrscraper-fetch` retrieves a known page and keeps the full response, so
  follow-up questions don't need another request.
- `mrscraper-web-search` finds pages when you don't have a URL yet.

## What MrScraper receives

MrScraper receives the page URLs, search queries, prompts and other inputs of
each tool call, and nothing else from your workspace. `scrapeHtml`,
`scrapeMarkdown`, `getScreenshot` and `scrapeJson` also save their result to
your MrScraper dashboard. Use the tools only on public pages you are allowed to
read. See the [Privacy Policy](https://mrscraper.com/privacy-policy) and
[Acceptable Use Policy](https://mrscraper.com/acceptable-use-policy).

## Support

[Documentation](https://docs.mrscraper.com/docs/getting-started/mcp-server#google-antigravity) ·
[support@mrscraper.com](mailto:support@mrscraper.com) ·
[Issues](https://github.com/mrscraper-com/mrscraper-antigravity-plugin/issues)
