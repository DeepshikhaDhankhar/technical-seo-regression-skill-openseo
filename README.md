# Technical SEO Regression & Risk Monitor

A reusable agent skill for finding **technical SEO regressions**, not just generating another generic audit.

It uses OpenSEO MCP to combine:

- Site Audit crawl data
- Crawl-to-crawl comparison
- Google Search Console performance
- Google Search Console URL Inspection
- Optional GA4 organic sessions, key events, transactions, and revenue

The result is a short list of technical fixes ranked by **actual organic and business exposure**, with engineering-ready remediation and validation steps.

## Slash command

`/technical-seo-regression`

## What it is built for

Run it after:

- Deployments
- Site migrations
- Redesigns
- CMS/template changes
- Routing changes
- Large internal-linking changes
- Sudden organic performance drops

Instead of returning "186 pages have missing meta descriptions", the workflow tries to answer:

> What changed since the previous crawl, which affected URLs actually matter, and what should engineering fix first?

## Requirements

1. OpenSEO MCP connected.
2. An OpenSEO project for the site.
3. Google Search Console connected for impact prioritization.
4. GA4 is optional but makes business/revenue prioritization stronger.

## OpenSEO MCP setup

Claude Code:

```bash
claude mcp add --transport http --scope user openseo https://app.openseo.so/mcp
```

Codex CLI:

```bash
codex mcp add openseo --url https://app.openseo.so/mcp
```

Then authenticate OpenSEO when prompted.

## Install this skill

This repo follows the Agent Skills `SKILL.md` pattern.

After you publish the folder to GitHub, install it with the Skills CLI:

```bash
npx skills add YOUR_GITHUB_USERNAME/technical-seo-regression-skill
```

Or copy the skill manually:

```bash
# Codex
mkdir -p ~/.codex/skills
cp -R .agents/skills/technical-seo-regression ~/.codex/skills/

# Claude Code
mkdir -p ~/.claude/skills
cp -R .agents/skills/technical-seo-regression ~/.claude/skills/
```

## Example prompts

```text
Run /technical-seo-regression on https://example.com.
The site deployed yesterday. Compare it with the last baseline and tell me what engineering should fix first.
```

```text
Run /technical-seo-regression on our site.
Prioritize any new canonical, status-code, indexability, internal-linking, or rendering-risk issues by GSC exposure.
```

```text
Run /technical-seo-regression after our migration.
Use GA4 too if connected and create engineering tickets for every Critical or High finding.
```

## How prioritization works

The skill uses a transparent heuristic:

```text
Risk Score =
Technical Severity
× Organic Exposure
× Business Importance
× Regression Factor
```

It is used only to sort work. It is not a traffic or revenue forecast.

## Important rendering caveat

OpenSEO Site Audit plus Search Console URL Inspection can identify **rendering-risk candidates**, but they do not prove what Google's live renderer can see in the final DOM.

When a page looks suspicious, the skill explicitly sends it to manual render validation using Google's Live URL Test or Rich Results Test rather than overstating the evidence.

## Repository structure

```text
.
├── README.md
└── .agents/
    └── skills/
        └── technical-seo-regression/
            └── SKILL.md
```
