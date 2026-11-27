# Search engine indexing

Last verified: 2026-11-27

Many AI assistants and agents find pages through web search indexes, especially Bing's and Brave's. A crawl policy and sitemap make a site indexable, but they do not tell a search engine the site exists. Every public site going through this playbook should do the steps below once it is live on its canonical hostname. The current scanner does not check any of this, so a passing scan does not mean the site is indexed.

## Applies to

Every public site with a canonical hostname. Skip staging, preview, and private hostnames. Never submit a URL that returns anything other than a 200 with real content.

## Prerequisites

- robots.txt allows Bingbot and has a `Sitemap:` line with the absolute sitemap URL. Bing reads this line, and it replaces the retired sitemap ping.
- The sitemap lists only canonical, 200-status URLs, with accurate `lastmod` dates.
- Pages have canonical links and are not marked `noindex`.

## Bing

Bing's index also feeds Microsoft Copilot and some partner AI products.

1. **Bing Webmaster Tools.** Add the canonical hostname as a site in [Bing Webmaster Tools](https://www.bing.com/webmasters/) ([add and verify a site](https://www.bing.com/webmasters/help/add-and-verify-site-12184f8b)). There are four ways to verify ownership:
   - DNS auto-verification through Domain Connect, if the DNS provider supports it.
   - A CNAME record. Prefer this one for Cloudflare-managed domains, because nothing has to change in the product code.
   - A `BingSiteAuth.xml` file at the site root.
   - A meta tag in the home page `<head>`.

   If the site is already verified in Google Search Console, importing it from there verifies it automatically and brings its sitemaps along. Imports are limited to 100 sites at a time and 1,000 sites per account. Signing in to the Webmaster Tools account is a human step. Account details belong in Nexus.
2. **Submit the sitemap** in the Sitemaps tool ([help](https://www.bing.com/webmasters/help/sitemaps-3b5cf6ed)). XML, RSS, Atom, and plain-text sitemaps are accepted. Then use URL Inspection to confirm the home page can be indexed.
3. **IndexNow**, so Bing hears about changes as soon as they happen ([protocol documentation](https://www.indexnow.org/documentation), [Bing's IndexNow help](https://www.bing.com/webmasters/help/indexnow-0z209wby)). Bing strongly recommends IndexNow over its own URL Submission API, which it says may be deprecated.
   - Generate a key of 8 to 128 letters, numbers, or dashes, and serve it as a UTF-8 text file named `<key>.txt` at the site root. The key is public by design.
   - On Cloudflare-proxied sites, turn on [Crawler Hints](https://developers.cloudflare.com/cache/advanced-configuration/crawler-hints/) instead of writing code. It sends IndexNow notices when cached content changes, and Bing's IndexNow dashboard lists Cloudflare as a submission source. Cloudflare documents only the dashboard toggle (Caching > Configuration). The operator token in Nexus could not turn it on through the API on 2026-11-27, so expect a human click.
   - Even with Crawler Hints on, submit every sitemap URL once through IndexNow at launch. Crawler Hints only reports pages as they change.
   - On Vercel and other hosts, no built-in option was found. After each production deploy, POST changed or new URLs to `https://api.indexnow.org/indexnow` with `{host, key, keyLocation, urlList}`. A small step in the existing deploy flow is enough. Do not add a new scheduled job just for this.
   - A 200 or 202 response means the notice was accepted. A 403 means the key file is wrong, and a 422 means the URLs do not match the host.
   - Engines that take part share submissions with each other. That includes Bing, Yandex, Seznam, Naver, Yep, and others ([live list](https://www.indexnow.org/searchengines.json)). Google does not take part.
   - Bing's IndexNow dashboard shows what was submitted, crawled, and indexed. It also lists important URLs that were indexed some other way, which points to gaps in the setup.
4. **Manual URL submission** is a fallback for a handful of important pages. The limit is 10,000 URLs per domain per day, shared across subdomains, and it resets at midnight UTC ([help](https://www.bing.com/webmasters/help/url-submission-62f2860b)).

## Brave

Submit the home page and a few key public pages one at a time through [Brave Search's URL submission form](https://search.brave.com/submit-url). The form takes one URL at a time, asks Brave to re-fetch it, and has no official API. A headless browser can fill it in. Do this once at launch and again after a major restructure. It publishes no limits.

## Removing or replacing pages

When a site or page is retired, renamed, or moved ([Bing's removal guide](https://www.bing.com/webmasters/help/content-removal-cb6c294d)):

1. Make the permanent change at the source. Return a 301 redirect to the replacement, return a 404 or 410 if nothing replaces it, or add `noindex`.
2. Remove the URL from the sitemap and send an IndexNow notice for it, so Bing re-crawls it sooner.
3. If the page must disappear quickly, use the Block URLs tool in Bing Webmaster Tools ([help](https://www.bing.com/webmasters/help/block-urls-264e560b)). It hides a URL or a whole directory from Bing and Copilot for 90 days, usually within 12 hours. It does not remove the page from the index, so step 1 is still required.

[Bing's content removal form](https://www.bing.com/webmaster/tools/contentremovalform/) is meant for people who do not own the site. Owners should use the steps above. When this note was verified, the form opened a sign-in page for copyright infringement notices when loaded without a Microsoft sign-in. It never gets pages indexed.

## Verification

- `https://<host>/<key>.txt` returns the key with a 200.
- An IndexNow submission for the home page returns 200 or 202.
- Webmaster Tools shows the site as verified and the sitemap as processed without errors.
- After a few days, `site:<host>` in Bing returns the site's pages. Later, the AI Performance report in Webmaster Tools shows which pages Copilot and Bing AI answers cite ([help](https://www.bing.com/webmasters/help/ai-performance-9f8e7d6c)). Indexing takes time, so record this as pending in the handoff instead of waiting for it.

## How this was verified

The Bing help pages and Brave's form were loaded in a headless browser on 2026-11-27. The Bing CNAME record format is shown only inside Webmaster Tools after a site is added.
