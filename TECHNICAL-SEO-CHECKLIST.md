# Technical SEO Checklist

Source spreadsheet: SEO TECH
URL: https://docs.google.com/spreadsheets/d/18EmhX3K9zQkitQeIr9TzT4sFPPMvNbGcIoGDsL5SKrk/edit

## 1. Crawl And Indexability

- Run a crawl with Screaming Frog.
- Check whether important pages return HTTP 200.
- Check robots.txt rules.
- Confirm robots.txt is at the correct root for each protocol, host, and subdomain.
- Confirm live production does not contain `Disallow: /` unless the whole site should be blocked.
- Confirm important pages and render resources are not blocked by robots.txt, CDN, hosting, firewall, or security rules.
- Confirm pages intended to stay out of Google use `noindex`, password protection, or removal instead of relying on robots.txt.
- Confirm `noindex` pages are crawlable so Google can see the `noindex` directive.
- Confirm sitemap URLs in robots.txt are fully qualified and current.
- Check pages blocked by robots meta tags.
- Check canonical tags.
- Check sitemap.xml and whether important URLs are included.
- Check if Google has indexed the site using `site:domain.com`.

Tools from sheet:

- Screaming Frog
- Bulk HTTP Status Checker
- Robots Exclusion Checker
- Robots.txt Checker
- Manual Sitemap Generator
- Google Search Console robots.txt report
- Google Search Console URL Inspection

## 2. Metadata And SERP Appearance

- Review title tags.
- Review meta descriptions.
- Check missing, duplicate, or overly long metadata.
- Check Open Graph tags for Facebook sharing.
- Check Twitter/X card tags.
- Confirm important pages have descriptive headings.

Tools from sheet:

- SEO Meta 1 Click
- Facebook Debug Tool
- Twitter Card Validator

## 3. Broken Links And Redirects

- Find broken internal links.
- Find broken external links.
- Check redirect chains.
- Check redirect loops.
- Confirm old URLs redirect to the right new URLs.

Tools from sheet:

- Broken Link Checker
- Redirect Path Checker
- Bulk HTTP Status Checker

## 4. Duplicate Content

- Check internal duplicate pages.
- Check external copied content.
- Consolidate duplicate or near-duplicate URLs.
- Confirm canonical tags point to the preferred version.

Tools from sheet:

- Siteliner
- Copyscape

## 5. Core Web Vitals

- Test priority pages in PageSpeed Insights.
- Record LCP, INP, CLS, and performance opportunities.
- Prioritize fixes that affect real users on mobile.
- Re-test after implementation.

Common fixes from the sheet:

- Optimize images.
- Enable caching.
- Minify CSS.
- Defer unused JavaScript.
- Reduce JavaScript execution time.
- Break up long tasks.
- Serve next-gen image formats.
- Lazy-load offscreen images.
- Use CDN where appropriate.
- Enable Gzip or Brotli text compression.

Tools from sheet:

- PageSpeed Insights
- GTmetrix
- Pingdom
- CDN Performance Checker

## 6. Structured Data

- Identify pages eligible for structured data.
- Add schema only when it matches visible page content.
- Validate structured data.
- Fix invalid or misleading schema.

Tools from sheet:

- Structured Data Checker

## 7. Mobile And Rendering

- Check mobile friendliness.
- Check whether important content is visible to Googlebot.
- Review client-side rendering issues if the site uses JavaScript heavily.
- Confirm navigation and internal links are crawlable.
- Confirm CSS, JavaScript, images, and other required rendering resources are not blocked when they affect how Google understands the page.

Tools from sheet:

- Mobile Friendly Checker
- Fetch and Render
- Mobile First Index tool

## 8. AI Crawler And Search Visibility Controls

Use this only when the site owner wants to manage AI search visibility, AI training access, or crawler load.

- For Google AI Overviews and AI Mode, follow normal Google SEO fundamentals. There are no special AI-only files or schema required.
- Keep important pages crawlable and indexable for Google Search if Google AI visibility is desired.
- Use Googlebot robots.txt rules to manage crawling for Google Search and Google AI features.
- Use `nosnippet`, `data-nosnippet`, `max-snippet`, or `noindex` to control what can appear from a page in Google Search and Google AI features.
- Decide separately whether to allow or block AI search bots and AI training bots.
- OpenAI: allow `OAI-SearchBot` for ChatGPT search visibility; block `GPTBot` only if the owner wants to signal no OpenAI training use.
- Anthropic: allow `Claude-SearchBot` for Claude search visibility; block `ClaudeBot` only if the owner wants to signal no Anthropic training use.
- Common Crawl: block `CCBot` if the owner does not want inclusion in Common Crawl datasets.
- Google: `Google-Extended` controls certain Gemini/Vertex AI training and grounding uses, but does not affect Google Search inclusion or ranking.
- Verify current bot names against official provider documentation before changing robots.txt.

## 9. International SEO

Use this only if the site has multiple languages or country versions.

- Check hreflang implementation.
- Confirm return tags.
- Confirm canonical and hreflang do not conflict.

Tools from sheet:

- Hreflang Tag Checker
- Hreflang Tag Generator

## 10. WordPress Performance Notes

Only use these if the website is WordPress.

- LCP fixes: Hummingbird, Cloudflare, Optimole, WP Smush, WP Rocket, Asset CleanUp.
- INP fixes: Debloat, Hummingbird, WP Rocket, Asset CleanUp, SiteGround Optimizer, LiteSpeed Cache.
- CLS fixes: Optimole, OMGF, WP Rocket, Asset CleanUp.
- Security/database: Wordfence Security, WP DB-Manager.

## 11. Reporting Output

For each issue, log:

- Page URL
- Issue type
- Severity
- Evidence
- Recommended fix
- Tool used
- Owner
- Status
- Date checked
- Date fixed

Suggested statuses:

- Not started
- In progress
- Waiting for developer
- Fixed
- Re-test needed
- Verified
