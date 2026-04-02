# Claude Code Pro Skills Pack

> 17 production-ready custom skills for Claude Code CLI that make you 10x faster.
>
> Compatible with **[SkillsMP](https://skillsmp.com)**, **Claude Code**, **OpenAI Codex CLI**, and other `SKILL.md`-compatible tools.

## What's Included

| Skill | What It Does | Time Saved |
|-------|-------------|------------|
| **agent-sdk-builder** | Build production AI agents using Anthropic's Claude Agent SDK | 2-4 hours/agent |
| **api-scaffold** | Scaffolds REST API endpoints with validation, error handling, tests | 30-60 min/endpoint |
| **code-review** | Automated code review with security, performance, and style checks | 15-30 min/PR |
| **content-pipeline-architect** | Design automated multi-platform content pipelines with calendars + posts | 3-5 hours/pipeline |
| **customer-service-automation** | Design AI-powered customer service automation systems | 4-8 hours/system |
| **data-extraction-engine** | Extract structured data from websites, PDFs, APIs, emails, documents | 1-3 hours/pipeline |
| **debug-detective** | Systematically debugs errors by tracing code and finding root causes | 30-120 min/bug |
| **freelance-proposal-writer** | Generate personalized Upwork proposals from job postings | 20-30 min/proposal |
| **git-smart-commit** | Generates conventional commit messages from your staged changes | 2-3 min/commit |
| **healthcare-automation** | Design HIPAA-aware AI automation workflows for healthcare practices | 4-8 hours/system |
| **meeting-summarizer** | Transform meeting transcripts into structured summaries with action items | 15-30 min/meeting |
| **n8n-workflow-generator** | Generate importable n8n workflow JSON from natural language descriptions | 1-3 hours/workflow |
| **project-health-check** | Comprehensive project health audit (deps, config, tests, build) | 15-20 min/project |
| **shopify-listing-optimizer** | Generate complete SEO product listings from basic details | 20-30 min/listing |
| **shopify-store-audit** | Audit any Shopify store with scored report + actionable fixes | 1-2 hours/audit |
| **social-media-post-generator** | Generate platform-optimized posts from any input (URL, topic, product) | 30-60 min/post set |
| **youtube-content-engine** | Generate complete YouTube video packages — script, SEO, thumbnails | 2-4 hours/video |

## Directory Structure

Each skill follows the standard `SKILL.md` directory format:

```
skills/
├── agent-sdk-builder/SKILL.md
├── api-scaffold/SKILL.md
├── code-review/SKILL.md
├── content-pipeline-architect/SKILL.md
├── customer-service-automation/SKILL.md
├── data-extraction-engine/SKILL.md
├── debug-detective/SKILL.md
├── freelance-proposal-writer/SKILL.md
├── git-smart-commit/SKILL.md
├── healthcare-automation/SKILL.md
├── meeting-summarizer/SKILL.md
├── n8n-workflow-generator/SKILL.md
├── project-health-check/SKILL.md
├── shopify-listing-optimizer/SKILL.md
├── shopify-store-audit/SKILL.md
├── social-media-post-generator/SKILL.md
└── youtube-content-engine/SKILL.md
```

## Quick Install

### Claude Code

```bash
# Copy all skill directories to your Claude Code skills directory
cp -r skills/*/ ~/.claude/skills/

# Or symlink for easy updates
for skill in skills/*/; do
  ln -s "$(pwd)/$skill" ~/.claude/skills/$(basename "$skill")
done
```

### SkillsMP

Install directly from [SkillsMP](https://skillsmp.com) or point to individual skill directories.

### OpenAI Codex CLI

```bash
# Copy skill directories to your Codex skills location
cp -r skills/*/ ~/.codex/skills/
```

### Other SKILL.md-compatible Tools

Any tool that supports the `SKILL.md` convention can use these skills. Simply copy or symlink the skill directories into the tool's skills directory.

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

### agent-sdk-builder
- Scaffolds production AI agents using Anthropic's Claude Agent SDK
- Supports TypeScript and Python
- Generates tool definitions, computer use setup, and deployment configs
- Includes error handling, retry logic, and structured output patterns

### customer-service-automation
- Designs AI-powered customer service automation systems
- Email classification, ticket routing, and auto-responses
- Sentiment analysis and escalation workflows
- Integration patterns for helpdesk platforms

### data-extraction-engine
- Extracts structured data from websites, PDFs, APIs, emails, and documents
- Generates extraction scripts and parsers
- Builds data pipelines with validation and error handling

### healthcare-automation
- Designs HIPAA-aware AI automation workflows for healthcare practices
- Patient intake, scheduling, and billing automation
- Referral management and clinical documentation
- Compliance-first approach with audit trail support

### meeting-summarizer
- Transforms meeting transcripts into structured summaries
- Extracts action items, decisions, and follow-ups
- Efficiency analysis and participation metrics
- Works with any meeting format or transcript source

### youtube-content-engine
- Generates complete YouTube video packages from a single topic
- Script writing, SEO optimization, and thumbnail concepts
- Timestamps and chapter markers
- Multi-platform repurposed content (shorts, clips, social posts)

## Compatibility

These skills use the standard `SKILL.md` directory format and work with:

- **[Claude Code](https://docs.anthropic.com/en/docs/claude-code)** -- Anthropic's official CLI
- **[SkillsMP](https://skillsmp.com)** -- Skills marketplace for AI coding tools
- **[OpenAI Codex CLI](https://github.com/openai/codex)** -- OpenAI's coding agent
- Any tool that supports the `SKILL.md` convention

## Requirements

- A SKILL.md-compatible CLI tool (Claude Code, Codex CLI, etc.)
- Git (for git-smart-commit and code-review)
- Node.js project (for api-scaffold and project-health-check)
- Internet access (for shopify-store-audit)

## License

MIT — use in personal and commercial projects.

## Author

Built by [Kris](https://www.upwork.com/freelancers/~012be85fee901e77ee) — AI & Full-Stack Developer specializing in Claude Code, MCP servers, and AI automation.
