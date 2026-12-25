# Recent work

**English** · [Português](RECENT-WORK.pt-BR.md)

Projects updated in the 60 days before December 24, 2026. [Back to profile](README.md)

These are short summaries on purpose. Client names, business rules and implementation details are left out.

**How to read the numbers:** test counts are approximate and come from the source code. Time is the number of days with commits on the main branch, not hours worked.

## AI and automation

### Account operations with AI agents

Lets an AI agent request changes to company accounts without the power to execute them.

- **Status:** In production, private
- **Stack:** Ruby on Rails 8.1, PostgreSQL, Solid Queue, MCP, Google and Slack APIs
- **Techniques:** Human approval, idempotent executor, adapters with fakes, state machine, append-only audit log, architecture decision records
- **Tests:** ~1,100 Minitest cases, plus smoke tests for the MCP server and the API
- **AI use:** Claude Code with numbered specs, versioned prompts, project skills, a lessons log and one script that defines "done"
- **Time:** 11 days with commits, Dec 2026

### Marketing content platform

Plans and generates social media posts for several brands, with a compliance check before review.

- **Status:** Private, in development
- **Stack:** Ruby on Rails 8.1, PostgreSQL, Solid Queue, Hotwire, Claude API, S3, headless Chrome
- **Techniques:** Multi-tenancy, use cases, decorators and presenters, LLM output validated by JSON Schema, cost tracking
- **Tests:** ~1,300 RSpec cases, external calls stubbed
- **AI use:** Claude generates content in the product. Claude Code in development, with OpenSpec and rules by area
- **Time:** 7 days with commits, Oct to Dec 2026

### Email gateway for AI workflows

Connects a mailbox to an external AI application and replies in the same thread.

- **Status:** Private client
- **Stack:** Go, PostgreSQL, Gmail API, Docker
- **Techniques:** Pipeline by flow, request signing, encryption at rest, restricted outbound traffic, human approval
- **Tests:** ~40 Go tests with the race detector and a disposable PostgreSQL
- **AI use:** Claude Code as pair programmer, with lint, security and test gates
- **Time:** 1 day with commits, Dec 2026

### Clinical report automation

Turns coded dictation into formatted draft reports for professional review.

- **Status:** Private client
- **Stack:** Ruby on Rails 8.1 without a web layer, PostgreSQL, Prawn, Claude API
- **Techniques:** Deterministic parser, pipeline, data retention, golden tests with fictional data
- **Tests:** ~100 Minitest cases
- **AI use:** The optional LLM step only reviews and never writes the official text. Claude Code with OpenSpec, project memory and a hook that blocks unverified work
- **Time:** 3 days with commits, Nov to Dec 2026

### Personal invoice routine

Assists with issuing service invoices and sending them by email.

- **Status:** In use, private
- **Stack:** Python, GitHub Actions
- **Techniques:** Scripted steps, secrets kept outside the repository, explicit confirmation before sending
- **AI use:** A Claude Code skill runs the routine step by step
- **Time:** 4 days with commits, Dec 2026

## Ruby libraries

### PagBank Ruby SDK

Unofficial client for the PagBank recurring payments API.

- **Status:** [Public](https://github.com/djosino/pagbank-ruby-sdk)
- **Stack:** Ruby 3.3+, standard library only at runtime
- **Techniques:** Resource objects, deterministic idempotency keys, typed errors, webhook signature check, card and personal data masking
- **Tests:** ~370 RSpec cases. The suite fails below 95% line or 85% branch coverage
- **AI use:** Claude Code with `AGENTS.md`, rules, skills and specs that enforce repository conventions
- **Time:** 7 days with commits, Dec 2026

### Enel X Ruby SDK

Unofficial client for the Enel X partner API.

- **Status:** Published on [RubyGems](https://rubygems.org/gems/enel-ruby-sdk)
- **Stack:** Ruby 3.3+, standard library only at runtime
- **Techniques:** One class per endpoint, validation before the request, token cache, typed errors, request hook with data masking
- **Tests:** ~300 RSpec cases. The suite fails below 95% line or 85% branch coverage
- **AI use:** Claude Code with OpenSpec and skills to add an endpoint and to compare the SDK with its documentation
- **Time:** 6 days with commits, Oct to Dec 2026

## Business applications

### Membership subscriptions

Online sign-up, contracts, recurring billing and customer portal for a membership product.

- **Status:** In production, private client
- **Stack:** Ruby on Rails 8.1, Hotwire, PostgreSQL, Solid Queue, Tailwind CSS, S3, Docker
- **Techniques:** Use cases with result objects, service objects, policies, state machine, webhooks, idempotent jobs, PDF generation
- **Tests:** ~2,400 RSpec cases, plus Playwright end-to-end and accessibility tests
- **AI use:** BMAD for planning, OpenSpec for later changes, rules by area and automated issue triage with read-only access
- **Time:** 33 days with commits, Jul to Dec 2026

### Workplace compliance SaaS

B2B platform for occupational risk management and employee surveys.

- **Status:** Private
- **Stack:** Ruby on Rails 8.1, Hotwire, PostgreSQL, Solid Queue, Tailwind CSS, LLM APIs
- **Techniques:** Multi-tenancy, policies, query objects, importers with a shared base, staged extraction jobs with human review
- **Tests:** ~480 RSpec cases
- **AI use:** LLMs assist document extraction and survey analysis. Claude Code in development, with OpenSpec
- **Time:** 26 days with commits, May to Dec 2026

### Association management

Members, contributions, legal cases and official documents in one system.

- **Status:** In production, private client
- **Stack:** Ruby on Rails 8.1, Hotwire, Bootstrap, PostgreSQL, Solid Queue
- **Techniques:** Policies, decorators, audit trail, shared base class for PDF layouts, zero-downtime deploy scripts
- **Tests:** ~480 RSpec cases, with a floor of 93% line and 74% branch coverage
- **AI use:** Claude Code with rules by area, technical docs updated in the same change and automated issue triage
- **Time:** 60 days with commits, Oct 2025 to Dec 2026

### Contracts and procurement manager

Contracts, orders, budgets and purchase quotes with reports.

- **Status:** Private
- **Stack:** Ruby on Rails 8.1, Hotwire, PostgreSQL, Docker
- **Techniques:** Policies, decorators, shared model concerns, role-based permissions
- **Tests:** ~290 RSpec cases
- **AI use:** Claude in recent maintenance commits only
- **Time:** 42 days with commits, Sep 2024 to Dec 2026. Latest: framework upgrade, CI and releases

### Dividend tracker

Collects and organizes dividend data for stocks and real estate funds.

- **Status:** Private
- **Stack:** Ruby on Rails 8.1, PostgreSQL, Sidekiq, Redis
- **Techniques:** Service objects, background document processing
- **AI use:** Claude in recent maintenance commits only
- **Time:** 31 days with commits since 2016. Latest: container maintenance

## Websites and infrastructure

### Healthcare website

Institutional website with a custom theme and conversion tracking.

- **Status:** Private client
- **Stack:** WordPress block theme, PHP, JavaScript, Docker
- **Techniques:** Reusable block patterns, custom content types, design tokens, analytics events
- **AI use:** Claude Code with a `CLAUDE.md` that documents the design system and known pitfalls
- **Time:** 25 days with commits, May to Dec 2026

### Product landing page

Fast landing page with a savings simulator, replacing an older WordPress site.

- **Status:** Private client
- **Stack:** HTML, CSS and JavaScript with no build step, Nginx
- **Techniques:** Responsive images, self-hosted fonts, analytics events, contrast review
- **AI use:** Claude Code, with OpenSpec in the earlier version
- **Time:** 10 days with commits, Jun to Dec 2026

### Guest Wi-Fi portal

Captive portal that identifies visitors before granting internet access.

- **Status:** Private client
- **Stack:** Node.js, PostgreSQL, RADIUS, Docker
- **Techniques:** Server-side flow control, documented contract between components, recovery guide
- **Tests:** Validation tests and an end-to-end test with a router simulator
- **AI use:** Claude Code with a documented task cycle and decision log
- **Time:** 4 days with commits, Dec 2026

### Server monitoring

Monitoring and alerts for a server that runs several containerized applications.

- **Status:** In use, private
- **Stack:** Docker Compose, Make, open-source monitoring tools
- **Techniques:** Resource limits, private access only, documented setup
- **AI use:** Claude Code for configuration and documentation
- **Time:** 4 days with commits, Dec 2026
