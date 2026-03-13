# 7 Claude Code Skills That Save Me Hours Every Week

I've been using Claude Code as my primary development tool for months. Along the way, I built custom skills that automate the repetitive parts of my workflow.

Here are 7 skills I use daily — all available as drop-in `.md` files.

## 1. git-smart-commit

Tired of writing "fixed stuff" or spending 2 minutes crafting the perfect commit message?

This skill reads your staged diff, understands what changed, and generates a proper conventional commit message:

```
feat(auth): add OAuth2 Google login flow

- Add GoogleStrategy passport configuration
- Create /auth/google and /auth/google/callback routes
- Store Google profile data in user model
```

It detects the type (feat/fix/refactor/etc.), scope from file paths, and even flags breaking changes.

## 2. code-review

A senior dev in your terminal. Reviews your diff for:
- Security issues (injection, XSS, exposed secrets)
- Performance problems (N+1 queries, memory leaks)
- Error handling gaps
- Code quality and naming

Outputs a structured report with severity levels. I catch bugs before pushing now.

## 3. api-scaffold

Tell it a resource name, get a complete REST API:
- CRUD routes with proper HTTP methods
- Zod input validation schemas
- Error handling middleware
- Rate limiting
- Test file skeleton

Auto-detects Express vs Fastify, TypeScript vs JavaScript.

## 4. debug-detective

Give it an error message. It:
- Searches your codebase for the error origin
- Traces the call stack through files
- Lists top 3 probable root causes
- Checks common patterns (null refs, async issues, missing env vars)
- Suggests fixes with code snippets

Saved me hours on a mysterious `ECONNREFUSED` last week.

## 5. project-health-check

Full project audit in 30 seconds:
- Outdated dependencies?
- Missing .gitignore entries?
- .env and .env.example in sync?
- Tests passing?
- Build working?
- Security vulnerabilities?

Outputs a letter grade (A+ to F) with fix-now and improve-later lists.

## 6. shopify-listing-optimizer

For e-commerce devs: generate complete Shopify product listings from basic product details.
- SEO title, meta description
- HTML product description
- Bullet points, tags
- Social media caption
- 10 languages supported

I use this for my own store and for client work.

## 7. shopify-store-audit

Point it at any Shopify store URL. It audits:
- SEO health (meta tags, sitemap, structured data)
- Product catalog quality (missing descriptions, images, tags)
- Conversion optimization (trust signals, CTAs)
- Technical health (mobile, scripts, HTTPS)

Outputs a scored report card. Great for freelance proposals — audit a prospect's store and include findings in your pitch.

## How to Install

```bash
# Download the skill files
# Copy to your Claude Code skills directory
cp skills/*.md ~/.claude/skills/
```

Then use them as slash commands: `/git-smart-commit`, `/code-review`, etc.

## Get Them

All 7 skills available on [Gumroad](link) for $19, or build your own using the same pattern.

---

*I also build custom MCP servers and AI tools for businesses. Find me on [Upwork](https://www.upwork.com/freelancers/~012be85fee901e77ee).*

**Tags**: #claudecode #ai #developer-tools #productivity #shopify
