# Cloudflare Search for Agents

Last verified: 2026-11-27

This is an optional site-search endpoint for agents. It applies only when the site's hostname is served through a Cloudflare zone and the site has enough public content to be worth searching. Cloudflare announced it on 2026-11-25 ([blog post](https://blog.cloudflare.com/search-for-agents)), and it is available on every plan, including Free, with limits.

## What it does

Turning it on creates an AI Search instance for the zone, crawls and indexes the public site, and serves search on the site's own domain:

- `GET https://<host>/.well-known/search?q=<query>` returns Markdown excerpts with scores, not a generated answer.
- The same path accepts the HTTP `QUERY` method ([RFC 10008](https://www.rfc-editor.org/rfc/rfc10008.html)) with a plain-text or JSON `{"q": "..."}` body.
- Cloudflare adds `agent:*` meta tags (instructions, endpoint, method, documentation) to every page. When Markdown for Agents is also on, the same data appears as YAML front matter in Markdown responses.
- Access follows the zone's bot management, AI Crawl Control, and WAF rules.

## Applicability

- **Use it** for Cloudflare-proxied sites with meaningful public content, such as `raza.lol` and its subdomains.
- **Skip it** for sites hosted on Vercel or elsewhere without a Cloudflare proxy. Do not proxy a site through Cloudflare only to get this feature.
- **Overlap with WebMCP:** if the site already registers its own search tool, keep that tool. It searches real product data, while this endpoint only searches crawled pages. Both can coexist.

## Steps

1. Read the current [setup guide](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/) and [limits and pricing](https://developers.cloudflare.com/ai-search/platform/limits-pricing/).
2. Enable it from the zone's Quick Actions in the dashboard, or through the API if the guide documents one.
3. In **AI > AI Search**, check the crawl source, the pages it indexed, and the cache settings. Make sure it indexes only public pages.
4. Check that bot management, AI Crawl Control, and WAF rules do not block agents from the endpoint.
5. Verify a `GET` and a `QUERY` request against the live hostname. Also check that the `agent:*` meta tags appear in the page head.
6. Run a fresh IsItAgentReady scan.

## Open questions as of the last verification

The announcement did not say whether the endpoint honors robots.txt or Content Signals, whether the path is configurable, or how to enable it through the API. Check the current docs before relying on any of these.
