# Claude Code Pro Skills Pack

> 11 production-ready custom skills for Claude Code CLI that make you 10x faster.

## What's Included

| Skill | What It Does | Time Saved |
|-------|-------------|------------|
| **git-smart-commit** | Generates conventional commit messages from your staged changes | 2-3 min/commit |
| **code-review** | Automated code review with security, performance, and style checks | 15-30 min/PR |
| **api-scaffold** | Scaffolds REST API endpoints with validation, error handling, tests | 30-60 min/endpoint |
| **debug-detective** | Systematically debugs errors by tracing code and finding root causes | 30-120 min/bug |
| **project-health-check** | Comprehensive project health audit (deps, config, tests, build) | 15-20 min/project |
| **shopify-listing-optimizer** | Generate complete SEO product listings from basic details | 20-30 min/listing |
| **shopify-store-audit** | Audit any Shopify store with scored report + actionable fixes | 1-2 hours/audit |
| **content-pipeline-architect** | Design automated multi-platform content pipelines with calendars + posts | 3-5 hours/pipeline |
| **n8n-workflow-generator** | Generate importable n8n workflow JSON from natural language descriptions | 1-3 hours/workflow |
| **freelance-proposal-writer** | Generate personalized Upwork proposals from job postings | 20-30 min/proposal |
| **social-media-post-generator** | Generate platform-optimized posts from any input (URL, topic, product) | 30-60 min/post set |

## Quick Install

```bash
# Copy skills to your Claude Code skills directory
cp skills/*.md ~/.claude/skills/

# Or symlink for easy updates
ln -s $(pwd)/skills/*.md ~/.claude/skills/
```

## Usage

In Claude Code CLI, invoke any skill:

```
/git-smart-commit          # After staging your changes
/code-review               # Review recent changes
/api-scaffold users        # Scaffold a users API
/debug-detective "TypeError: Cannot read property 'map' of undefined"
/project-health-check      # Full project audit
/content-pipeline-architect # Design content automation pipeline
/n8n-workflow-generator    # Generate n8n workflow from description
/freelance-proposal-writer # Write tailored Upwork proposal
```

## Skill Details

### git-smart-commit
- Analyzes `git diff --cached` to understand your changes
- Generates conventional commit messages (feat/fix/docs/refactor/etc.)
- Auto-detects scope from file paths
- Detects breaking changes
- Shows message for approval before committing

### code-review
- Reviews diff for security vulnerabilities (injection, XSS, exposed secrets)
- Checks for performance issues
- Validates error handling patterns
- Identifies code duplication
- Outputs structured review with severity levels (critical/warning/info)
- Suggests specific fixes

### api-scaffold
- Creates CRUD endpoints (GET list, GET by ID, POST, PUT, DELETE)
- Adds Zod input validation schemas
- Proper HTTP status codes and error responses
- Rate limiting middleware
- Supports Express and Fastify
- Generates test file skeleton

### debug-detective
- Searches codebase for error origins
- Traces call stacks through the code
- Lists top 3 most likely root causes
- Checks common patterns: null refs, async issues, import errors
- Creates persistent debugging notes

### project-health-check
- Package.json audit (outdated deps, missing scripts)
- Environment variable validation (.env vs .env.example)
- Essential files check (README, LICENSE, .gitignore)
- Lint and test verification
- Build verification
- Health report card with pass/fail/warn

### shopify-listing-optimizer
- Takes product details (name, features, category, audience)
- Generates complete SEO listing: title, meta, description, bullets, tags, social caption
- 10 languages supported
- HTML output ready to paste into Shopify

### shopify-store-audit
- Audits any Shopify store from its public URL
- Checks SEO health, catalog quality, conversion optimization, technical health
- Outputs scored report card (A-F grade) with actionable fixes
- Uses only public data (no admin access needed)

### content-pipeline-architect
- Takes topic, brand voice, target platforms
- Generates 2-week content calendar
- Produces platform-specific posts (Twitter threads, LinkedIn articles, YouTube scripts, blog outlines)
- Designs n8n automation workflow for the pipeline
- Cross-platform content repurposing built in

### n8n-workflow-generator
- Describe what you want to automate in plain English
- Generates valid, importable n8n workflow JSON
- Includes proper node connections, error handling, credential placeholders
- Supports 30+ node types: triggers, API calls, AI nodes, conditionals
- Outputs JSON file ready for n8n import

### freelance-proposal-writer
- Paste any Upwork job posting
- Extracts client needs, required skills, budget signals
- Generates tailored cover letter under 200 words
- Mirrors client's language for higher response rates
- Includes submission checklist and boost tips

### social-media-post-generator
- Takes any input: URL, topic, product details, or file
- Generates platform-specific posts (Twitter, LinkedIn, Instagram, Facebook, TikTok)
- Respects character limits and platform conventions
- Includes hashtag strategies, CTA, and image/video concepts
- Optional A/B test variants and scheduling recommendations

## Requirements

- Claude Code CLI (any version with custom skills support)
- Git (for git-smart-commit and code-review)
- Node.js project (for api-scaffold and project-health-check)
- Internet access (for shopify-store-audit)

## License

MIT — use in personal and commercial projects.

## Author

Built by [Kris](https://www.upwork.com/freelancers/~012be85fee901e77ee) — AI & Full-Stack Developer specializing in Claude Code, MCP servers, and AI automation.
