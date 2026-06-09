# SEO Brain

Use this file as the standing context for SEO questions in this project.

## Project Rule

When answering SEO questions for this project, do not guess. Base answers on:

- Google's official Search documentation when the question involves Google SEO, indexing, crawling, AI Overviews, AI Mode, structured data, snippets, or technical requirements.
- The SEO TECH Google Sheet for technical SEO tools, Core Web Vitals notes, and resources.
- The local project files in this folder:
  - SEO-ACTION-PLAN.md
  - TECHNICAL-SEO-CHECKLIST.md

## Main Google SEO Principle

Google's current guidance says optimization for AI features in Google Search is still SEO. There are no special AI-only requirements for appearing in AI Overviews or AI Mode.

Prioritize:

- helpful, reliable, people-first content
- crawlable and indexable pages
- clear internal linking
- good page experience
- visible text content
- useful images and videos
- structured data that matches visible page content
- updated Google Business Profile or Merchant Center data when relevant

Avoid treating these as required Google AI SEO tactics:

- `llms.txt` for Google AI Search
- special AI-only markup
- artificial content chunking
- robotic rewriting only for AI
- fake mentions or low-quality backlinks
- thin pages for every keyword variation

## SEO TECH Google Sheet

Spreadsheet:
https://docs.google.com/spreadsheets/d/18EmhX3K9zQkitQeIr9TzT4sFPPMvNbGcIoGDsL5SKrk/edit

Spreadsheet title:
SEO TECH

Tabs:

- FREE Tools List
- Core Web Vitals Cheatsheet
- Resources

Important tools from the sheet:

- Screaming Frog: technical crawl and audit report
- SEO Meta 1 Click: metadata checks
- Siteliner: internal duplicate content
- Copyscape: external duplicate content
- Broken Link Checker: broken links
- Mobile Friendly Checker: mobile usability
- Bulk HTTP Status Checker: HTTP status checks
- Redirect Path Checker: redirect chains
- Structured Data Checker: schema and rich result validation
- PageSpeed Insights: Core Web Vitals
- GTmetrix and Pingdom: speed testing
- Hreflang tools: international SEO
- Robots tools: robots.txt, canonical, and indexability checks
- Fetch and Render: rendering checks

## Technical SEO Workflow

For a site audit, use this order:

1. Crawl and indexability
2. Metadata and SERP appearance
3. Broken links and redirects
4. Duplicate content
5. Core Web Vitals
6. Structured data
7. Mobile and rendering
8. International SEO if applicable
9. WordPress performance notes if the site is WordPress
10. Reporting and retesting

## Robots.txt Knowledge

Use this as standing context for robots.txt questions, but verify against official docs when the question involves current Google Search, AI Overviews, AI Mode, crawler behavior, or AI bot user agents.

Core rule:

- `robots.txt` controls crawling, not indexing.
- Do not use `robots.txt` to hide pages from Google Search results. Use `noindex`, password protection, or remove the page.
- For `noindex` to work, the page must be crawlable. If robots.txt blocks the URL, Google may not see the `noindex` rule.
- A missing or empty robots.txt file generally means Google can crawl all URLs.
- Put `robots.txt` at the root of the exact protocol, host, and port it applies to, for example `https://example.com/robots.txt`.
- Rules are path and case sensitive.
- Avoid blocking CSS, JavaScript, images, or other resources needed for Google to render and understand important pages.
- Add fully qualified sitemap URLs when useful, for example `Sitemap: https://example.com/sitemap.xml`.

Google Search and AI:

- For Google AI Overviews and AI Mode, normal SEO fundamentals still apply. There are no special AI-only technical requirements, special AI files, or special schema required.
- To appear as a supporting link in Google AI features, a page must be indexed and eligible to appear in Google Search with a snippet.
- For Google Search AI features, Googlebot crawling controls are the relevant robots.txt controls.
- To limit what appears from a page in Google Search and AI features, use preview controls such as `nosnippet`, `data-nosnippet`, `max-snippet`, or use `noindex` where appropriate.
- `Google-Extended` is for controlling use in certain Gemini/Vertex AI training and grounding systems. It does not affect Google Search inclusion and is not a Google Search ranking signal.

AI crawler distinction:

- OpenAI `OAI-SearchBot` is for ChatGPT search visibility. `GPTBot` is for OpenAI training use. These can be allowed or blocked separately.
- Anthropic `Claude-SearchBot` is for Claude search quality. `ClaudeBot` is for training-related crawling. `Claude-User` is user-triggered fetching.
- Common Crawl `CCBot` is for Common Crawl datasets and can be blocked with `User-agent: CCBot` and `Disallow: /`.
- Blocking training bots may protect content from some training uses, but blocking search bots may reduce visibility in those AI search products.

Common safe starter template when search visibility is the priority:

```txt
User-agent: *
Disallow:

Sitemap: https://example.com/sitemap.xml
```

Common mistakes:

- Accidentally pushing `Disallow: /` to production.
- Blocking important crawl/render resources.
- Thinking `Disallow` means `noindex`.
- Forgetting separate robots.txt files for subdomains, alternate protocols, or important hosts.
- Not checking CDN, firewall, hosting, or security rules that may block crawlers even when robots.txt allows them.

Testing workflow:

- Open `https://domain.com/robots.txt` in a browser.
- Use Google Search Console robots.txt report for fetched files, errors, warnings, and recrawl requests.
- Use URL Inspection to test whether Google can access a specific URL.
- Use tools from the SEO TECH sheet: Robots Exclusion Checker, Robots.txt Checker, Manual Sitemap Generator, Fetch and Render, and Screaming Frog.

Verified references:

- Google Search Central: Introduction to robots.txt
- Google Crawling Infrastructure: Create and submit a robots.txt file
- Google Search Central: Block Search indexing with `noindex`
- Google Search Central: AI features and your website
- Google common crawlers: Googlebot and Google-Extended
- OpenAI Developers: Overview of OpenAI crawlers
- Anthropic Help Center: Anthropic bots and robots.txt
- Common Crawl: CCBot

## Reporting Format

For each issue, capture:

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

Statuses:

- Not started
- In progress
- Waiting for developer
- Fixed
- Re-test needed
- Verified

## First Data Needed For Any Real Audit

Ask for or confirm:

- website/domain
- business or niche
- target location
- top services, products, or topics
- main conversion goal
- Google Search Console access
- Google Analytics access
- CMS/platform, especially whether it is WordPress
