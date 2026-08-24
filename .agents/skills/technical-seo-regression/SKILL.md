---
name: technical-seo-regression
description: "Detect technical SEO regressions after releases, migrations, redesigns, CMS changes, or template changes using OpenSEO crawl data, Google Search Console, and optional GA4. Prioritize fixes by organic and business risk. Use when asked what broke, what changed, which technical SEO issues matter most, or what engineering should fix first."
---

# OpenSEO Technical SEO Regression & Risk Monitor

## Goal

Answer one question:

**What technically changed, what is newly broken, and what should engineering fix first based on actual search and business exposure?**

Use this workflow after a release, migration, redesign, CMS change, routing change, template change, or when organic performance drops and a technical cause is suspected.

This is not a generic SEO audit. The workflow is built to separate **new regressions** from **pre-existing issues**, enrich affected URLs with first-party search data, and turn the result into an engineering-ready priority list.

## Required inputs

- Domain or start URL
- `projectId`
- Optional `baselineAuditId`
- Optional release/deploy date
- Optional list of priority or revenue-driving URLs
- Optional crawl page budget
- Optional request for Lighthouse/Core Web Vitals depth

If the user does not know the `projectId`, use `list_projects`. If no project matches the domain, use `create_project`.

## Project context

1. Call `get_project_context` first.
2. Use the business overview, key pages, product areas, and goals to decide which regressions matter most.
3. Check the research log for the latest entry beginning with `Technical SEO regression baseline:`. If it contains an audit ID, use that as the baseline unless the user supplied a different `baselineAuditId`.
4. If there is no prior baseline, say clearly that this run establishes the baseline. Do **not** describe an issue as a regression unless there is evidence it was absent or materially different in the baseline.
5. At the end of every successful run, save the current audit ID to the research log so the next run can compare against it.

## OpenSEO MCP tools

Use these tools when available:

- `whoami`: confirm the OpenSEO connection.
- `list_projects` / `create_project`: resolve the project.
- `get_project_context` / `update_project_context`: read durable business context and store the next baseline.
- `run_site_audit`: run the current crawl.
- `get_audit_status`: wait for the crawl to complete.
- `get_audit_issues`: retrieve prioritized technical issues.
- `get_audit_pages`: retrieve per-page crawl evidence such as status, fetch outcome, title, description, word count, indexability, crawl depth, and link counts.
- `get_search_console_performance`: add first-party clicks, impressions, CTR, and position.
- `inspect_urls`: check Google Search Console index status, last crawl, declared vs Google-selected canonical, and mobile/rich-results verdicts for up to 10 URLs per call.
- `get_google_analytics_organic_landing_pages`: optional. Add organic sessions, engagement, key events, transactions, and revenue when GA4 is connected.
- `get_google_analytics_key_events`: optional. Add conversion/key-event context.
- `get_google_analytics_ecommerce_performance`: optional. Add landing-page transaction and purchase-revenue context for ecommerce sites.

Do not require GA4. The workflow must still work with Site Audit + Search Console.

## Workflow

### 1. Confirm connection and scope

1. Call `whoami`.
2. Resolve `projectId`.
3. Read `get_project_context`.
4. Confirm the domain/start URL and crawl scope.
5. If the user supplied a release date, preserve it for the impact analysis.
6. If the user supplied priority URLs, treat them as business-critical tie-breakers.

### 2. Resolve the baseline

Use this order:

1. User-supplied `baselineAuditId`.
2. Latest `Technical SEO regression baseline:` audit ID in the project research log.
3. No baseline.

If there is no baseline:

- Continue with the current crawl.
- Label the output **Initial technical SEO baseline**.
- Report current risks, not regressions.
- Save the completed audit ID for the next run.

### 3. Run the current site audit

Call `run_site_audit`.

- Use the user-supplied page budget when provided.
- Otherwise use the normal/default crawl budget.
- Leave Lighthouse off unless the user asked for performance/Core Web Vitals depth.
- Poll `get_audit_status` sensibly until the audit completes. Do not hammer the status endpoint.
- If the audit fails after crawling pages, use the retained partial results and say the crawl is partial.

Then call:

- `get_audit_issues`
- `get_audit_pages`

### 4. Load the baseline evidence

If a baseline audit exists, call:

- `get_audit_issues` with the baseline audit ID
- `get_audit_pages` with the baseline audit ID

Normalize issue rows by:

`URL + issueType`

Classify each current issue as:

- **New**: present now, absent in baseline.
- **Worsened**: same issue existed but current evidence is materially worse.
- **Existing**: present in both with no material worsening.
- **Resolved**: present in baseline, absent now.

For page-level signals, flag meaningful changes such as:

- 2xx → 3xx/4xx/5xx
- fetchable → blocked/error
- indexable → non-indexable
- previously healthy metadata/headings becoming missing or empty
- material crawl-depth or internal-link deterioration when the page is important

Do not call something a regression merely because it appears in the current crawl.

### 5. Cluster regressions before prioritizing

Group new or worsened issues by likely shared cause:

- Same directory/path
- Same template/page type
- Same status-code pattern
- Same canonical/indexability pattern
- Same missing metadata/heading pattern
- Same release window

Prefer a template-level explanation over 50 duplicate URL-level explanations when the evidence supports it.

Examples:

- 42 product pages gained the same canonical issue → likely template regression.
- 18 old URLs became 404 after a migration → likely redirect/routing regression.
- A pricing template became thin/missing key crawlable text → potential rendering/template regression requiring render validation.

Separate **evidence** from **inference**.

### 6. Add Search Console exposure

Call `get_search_console_performance` with page-level dimensions for the most useful recent complete period, normally the last 28 days.

Join GSC performance to affected URLs.

For each affected URL, capture where available:

- Clicks
- Impressions
- CTR
- Average position

If an important affected URL is missing from the broad page-level result, run a targeted page filter for that URL rather than treating it as having zero search demand.

If a release date is provided and there is enough complete GSC data on both sides, compare sensible pre-release and post-release windows. Account for Search Console reporting lag and avoid interpreting incomplete recent days as a decline.

### 7. Inspect Google's indexed state for the highest-risk URLs

Rank candidates provisionally, then call `inspect_urls` on the highest-risk URLs, in batches of up to 10.

Use URL Inspection to verify:

- Index/coverage state
- Last crawl time
- User-declared canonical
- Google-selected canonical
- Mobile/rich-results verdicts when returned

Escalate issues when the technical regression is supported by Google's indexed state, for example:

- Google-selected canonical changed away from the intended URL.
- A previously important URL is no longer indexed.
- Google has not recrawled since the fix/release, so impact is not yet confirmable.

Important: `inspect_urls` reports Google's indexed/inspection state. It does **not** prove what Google's live renderer can currently see in the final DOM.

### 8. Flag rendering-risk candidates carefully

OpenSEO's crawler and Search Console URL Inspection do not, by themselves, prove that Google can see every JavaScript-rendered element.

Create a **Manual rendering verification required** queue when evidence suggests a possible rendering problem, such as:

- A commercially important page is crawlable but critical visible content appears absent or unexpectedly thin in crawl evidence.
- The page is indexable but Google selects an unexpected canonical after a frontend/template change.
- A template shows a sudden site-wide content or heading disappearance after deployment.
- The user has independent evidence that Google's Rich Results Test or live URL test is missing critical content.

For these URLs, recommend validating the exact missing text in:

- GSC Live URL Test / tested HTML
- Google's Rich Results Test rendered HTML
- JavaScript console messages / failed resources

Do not claim "Google cannot render the page" unless that has actually been verified.

### 9. Add optional GA4 business impact

If GA4 is connected, use `get_google_analytics_organic_landing_pages` to enrich affected URLs with organic sessions, key events, transactions, and revenue.

Use `get_google_analytics_key_events` when conversion context is important.

For ecommerce, use `get_google_analytics_ecommerce_performance` with a landing-page breakdown when revenue data is available.

If GA4 is not connected, use the phrase **organic exposure**, not **revenue at risk**.

### 10. Calculate a Technical SEO Risk Score

Use the score only for prioritization. It is a heuristic, not a forecast and not a Google metric.

#### Technical severity

- Critical OpenSEO issue or indexation/canonical failure: **5**
- Warning-level technical issue: **3**
- Informational/hygiene issue: **1**

#### Organic exposure

Use the strongest available recent GSC signal:

- ≥10,000 impressions or ≥1,000 clicks: **5**
- 1,000–9,999 impressions or 100–999 clicks: **4**
- 100–999 impressions or 10–99 clicks: **3**
- Some recorded GSC exposure below those thresholds: **2**
- No recorded GSC exposure: **1**

#### Business importance

- Revenue/key-event page, explicit priority page, or core commercial template: **3**
- Meaningful organic landing page but no confirmed conversion/revenue signal: **2**
- Unknown or low business importance: **1**

#### Regression factor

- New or materially worsened since baseline: **2**
- Existing issue or no baseline available: **1**

Formula:

`Risk Score = Technical Severity × Organic Exposure × Business Importance × Regression Factor`

Priority bands:

- **Critical:** 75+
- **High:** 40–74
- **Medium:** 15–39
- **Low:** under 15

If the score and professional judgment disagree, explain why. Do not hide behind the score.

### 11. Diagnose the likely root cause

For each Critical or High issue, provide the most likely cause supported by the pattern.

Good examples:

- Redirect map missing after migration.
- Canonical template changed in a release.
- Robots/meta robots rule applied at template level.
- Navigation change increased crawl depth and removed internal links.
- Frontend rendering/data dependency may be withholding critical content from crawlers.
- CMS template removed or duplicated headings/titles.

Label it **Likely cause** unless directly verified.

### 12. Create engineering-ready tickets

For every Critical and High priority item, output:

**Issue**  
Short technical title.

**Affected URLs / template**  
Exact URLs, path pattern, or template.

**What changed**  
Current evidence vs baseline.

**Search/business exposure**  
GSC metrics and GA4 metrics when available.

**Google index evidence**  
Relevant `inspect_urls` findings.

**Likely cause**  
Evidence-based inference.

**Recommended fix**  
Concrete implementation direction.

**Validation**  
Exactly how to prove the fix after deployment.

Example validation steps:

1. Re-run the OpenSEO crawl.
2. Confirm the issue no longer appears.
3. Re-run `inspect_urls` after Google recrawls where relevant.
4. For suspected JS/rendering issues, verify critical text in Google's rendered HTML.
5. Compare GSC/GA4 trend only after enough complete post-fix data exists.

### 13. Save the next baseline

After a successful run, use `update_project_context` to append a durable research-log entry in this format:

`Technical SEO regression baseline: auditId=<CURRENT_AUDIT_ID>; domain=<DOMAIN>; date=<YYYY-MM-DD>; summary=<SHORT VERDICT>`

On the next run, this becomes the default comparison baseline unless the user chooses another audit.

## Output format

Start with:

# Technical SEO Regression Report

**Domain:**  
**Current audit:**  
**Baseline audit:**  
**Release date:** if supplied  
**Coverage:** pages crawled / crawl scope  
**Verdict:** one or two sentences

Then:

## Fix these first

Return no more than 5 items, ordered by Risk Score.

| Priority | Issue | URL/template | What changed | GSC exposure | Business impact | Risk score |
|---|---|---|---|---:|---|---:|

Then:

## Engineering tickets

Include one concise ticket for each Critical/High item.

Then:

## New regressions

List all verified new/worsened issue groups.

## Resolved since baseline

List meaningful resolved issues.

## Existing issues

Keep this short. Do not let old hygiene issues bury regressions.

## Manual rendering verification required

Only include this section when there are genuine candidates.

## Method and limitations

State:

- Which OpenSEO audit IDs were compared.
- GSC date range used.
- Whether GA4 was available.
- Whether URL Inspection was run.
- Whether rendering was directly verified or only flagged for manual validation.
- Any crawl/page-limit or data-lag limitation.

## Guardrails

- Never call a current issue a regression without a baseline or other historical evidence.
- Never equate "crawl successful" with "all critical content rendered successfully."
- Never equate OpenSEO crawler output with Google's rendered DOM.
- Never say "revenue at risk" unless GA4 or another direct business-value source supports it.
- Use "no recorded data" instead of assuming zero traffic or zero value.
- Search Console's most recent days can be incomplete; avoid false post-release conclusions.
- URL Inspection reports Google's known/indexed state, not a guaranteed live render.
- Separate tool evidence from inference.
- Prioritize technical issues that affect important pages, indexation, canonicals, crawl paths, status codes, or critical content. Deprioritize cosmetic SEO hygiene unless it materially affects the site.
- Keep the report engineering-ready. Every high-priority finding must have evidence, a fix, and a validation step.
