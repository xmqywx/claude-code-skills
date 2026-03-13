# Reddit Post: Claude Code Skills Pack

**Subreddits:** r/ClaudeAI, r/ChatGPTCoding, r/SideProject

---

**Title:** I built 10 Claude Code skills that save me 2-3 hours every day

**Body:**

I've been using Claude Code as my primary dev tool for months. I kept noticing I was repeating the same workflows:

- Writing commit messages manually
- Doing code reviews against the same checklist
- Scaffolding API endpoints with the same patterns
- Writing Upwork proposals from scratch

So I turned each workflow into a Claude Code skill.

**The 10 skills:**

| Skill | What it does |
|-------|-------------|
| git-smart-commit | Analyzes diff, generates conventional commit |
| code-review | 30-point review (security, perf, quality) |
| api-scaffold | CRUD endpoints with validation + tests |
| debug-detective | Traces errors, finds root causes |
| project-health-check | Full project audit report card |
| content-pipeline-architect | Multi-platform content calendars |
| n8n-workflow-generator | Natural language → importable n8n JSON |
| freelance-proposal-writer | Job posting → tailored cover letter |
| shopify-listing-optimizer | Product details → SEO listing |
| shopify-store-audit | Store URL → scored audit report |

**Setup:**

```bash
cp skills/*.md ~/.claude/skills/
```

Then type `/code-review` or `/n8n-workflow-generator` in Claude Code.

**How they work:**

Each skill is a SKILL.md file that teaches Claude a specific workflow with structured steps, checklists, and output formats. It's like giving Claude a playbook for each task.

The most useful one for me is probably `n8n-workflow-generator` — I describe an automation in plain English and get valid JSON I can import directly into n8n. Built 10 production templates this way.

The `freelance-proposal-writer` is a close second — paste a job posting, get a tailored proposal under 200 words.

Happy to share the code-review skill for free if anyone wants to try it. Feedback welcome.

Full pack ($29): https://xmqywx.gumroad.com/

---

*Note for r/ClaudeAI: I build MCP servers and Claude Code skills professionally. Also published shopify-store-mcp (16 tools) and google-sheets-mcp (14 tools) on npm.*
