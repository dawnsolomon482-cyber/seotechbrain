# SEO Action Plan

Date: 2026-06-08

## Goal

Improve the website's visibility in Google Search, including AI features like AI Overviews and AI Mode, by focusing on foundational SEO, useful content, technical accessibility, and measurable business outcomes.

## Core Principle

Google's current guidance is clear: AI search optimization is still SEO. There are no special AI-only ranking files or magic markup required. The priority is to make pages crawlable, useful, unique, well structured, and satisfying for real users.

## Phase 1: Baseline Audit

- Confirm the website/domain.
- Check if pages are indexed using `site:example.com`.
- Verify Google Search Console access.
- Confirm Google Analytics or another conversion tracking tool is installed.
- Review robots.txt, sitemap.xml, canonical tags, and indexability.
- Check page speed and mobile usability.
- Identify top business goals: calls, purchases, bookings, leads, signups, or visits.

## Phase 2: Keyword And Intent Map

- List the main products, services, or topics.
- Group keywords by intent:
  - Informational: users researching or learning.
  - Commercial: users comparing options.
  - Transactional: users ready to buy, book, call, or inquire.
  - Local: users searching near a location.
- Map one primary intent to one main page.
- Avoid creating thin pages for every keyword variation.

## Phase 3: Content Plan

- Create helpful, non-generic content based on real experience.
- Add unique details that competitors cannot easily copy:
  - actual process
  - pricing logic
  - local context
  - before and after examples
  - case studies
  - FAQs from real customers
  - photos or videos from actual work
- Structure each page with clear headings, short sections, and direct answers.
- Add high-quality images with descriptive alt text when useful.

## Phase 4: Technical SEO

- Make sure important content is visible as text, not only inside images.
- Ensure pages return HTTP 200 and are not blocked from crawling.
- Review robots.txt for each important host and subdomain.
- Do not use robots.txt as an indexing removal method. Use `noindex`, password protection, or remove the page when the goal is to keep a URL out of Google Search.
- Keep pages with `noindex` crawlable so Google can see the directive.
- Do not block CSS, JavaScript, images, or other resources needed for Google to render important pages.
- Confirm sitemap URLs in robots.txt are fully qualified and current.
- Maintain internal links from important pages to related pages.
- Use structured data where it fits the visible page content.
- Keep Google Business Profile and Merchant Center updated if relevant.
- Reduce duplicate or near-duplicate pages.

### Technical SEO Source Sheet

Use this spreadsheet as the technical SEO resource hub:

- Spreadsheet: SEO TECH
- URL: https://docs.google.com/spreadsheets/d/18EmhX3K9zQkitQeIr9TzT4sFPPMvNbGcIoGDsL5SKrk/edit
- Tabs:
  - FREE Tools List
  - Core Web Vitals Cheatsheet
  - Resources

Important tools from the sheet:

- Screaming Frog: technical crawl and audit report
- SEO Meta 1 Click: metadata spot checks
- Siteliner and Copyscape: duplicate content checks
- Broken Link Checker: broken link discovery
- Mobile Friendly Checker: mobile usability
- Bulk HTTP Status Checker: status code checks
- Redirect Path Checker: redirect chain checks
- Structured Data Checker: schema and rich result checks
- PageSpeed Insights, GTmetrix, and Pingdom: speed and Core Web Vitals checks
- Hreflang tools: international SEO checks when relevant
- Robots Exclusion Checker and Robots.txt Checker: robots, indexability, and canonical checks

## Phase 5: AI Search Readiness

- Do not add `llms.txt` just for Google AI Search.
- Do not "chunk" pages only for AI.
- Do not rewrite content into robotic AI-style wording.
- Do not chase fake mentions or low-quality backlinks.
- Focus on pages that answer real, specific user questions better than generic competitors.
- For Google AI Overviews and AI Mode, make sure important pages are crawlable, indexable, eligible for snippets, internally linked, and useful to people.
- Use Googlebot robots.txt controls for Google Search and Google AI features.
- Use `nosnippet`, `data-nosnippet`, `max-snippet`, or `noindex` if the site owner wants to limit what Google can show from a page.
- Treat AI search bots and AI training bots separately. For example, `OAI-SearchBot` and `Claude-SearchBot` affect AI search visibility, while `GPTBot`, `ClaudeBot`, `CCBot`, and `Google-Extended` relate more to training/data-use controls.
- Verify current AI crawler user-agent names against official provider documentation before editing robots.txt.

## Phase 6: Measurement

Track these weekly:

- Google Search Console clicks
- Google Search Console impressions
- average position
- indexed pages
- queries gaining impressions
- conversions from organic traffic
- engaged sessions or time on page
- leads, calls, purchases, bookings, or signups

## First Questions To Fill In

- What is the website/domain?
- What business or niche is this?
- What location are we targeting?
- What are the top 3 services, products, or topics?
- What is the main conversion goal?
- Do we already have Google Search Console access?

## Official References

- Google Search Central: AI features and your website
- Google Search Central Blog: Top ways to ensure your content performs well in Google's AI experiences on Search
- Google Search Central: SEO Starter Guide
