# Projects

**English** · [Português](../pt-br/projetos.md) · [Back to profile](../README.md)

A selection of recent work. For private projects, client names and internal details are left out.

## Business systems

### Membership subscription platform

*In production · private client*

- **Need:** move member sign-up, contracts and monthly billing online.
- **Solution:** online sign-up, contracts, recurring billing and customer portal in a single flow.
- **Technical highlights:** state machine for the subscription lifecycle, webhooks, idempotent jobs, end-to-end and accessibility tests.
- **Technologies:** Ruby on Rails, Hotwire, PostgreSQL, Solid Queue, Tailwind CSS, S3, Docker

### Association management

*In production · private client*

- **Need:** bring members, contributions, legal cases and official documents into one place.
- **Solution:** management system with permissions, change history and PDF documents.
- **Technical highlights:** audit trail, shared base for documents and zero-downtime deployment.
- **Technologies:** Ruby on Rails, Hotwire, Bootstrap, PostgreSQL, Solid Queue

### Workplace compliance SaaS

*Private project*

- **Need:** help companies manage occupational risks and run employee surveys.
- **Solution:** B2B platform with surveys, data import and AI-assisted document extraction.
- **Technical highlights:** tenant isolation, staged processing and human review.
- **Technologies:** Ruby on Rails, Hotwire, PostgreSQL, Solid Queue, LLM APIs

### Contracts and procurement manager

*Private project*

- **Need:** keep track of contracts, orders, budgets and quotes.
- **Solution:** management system with reports and role-based permissions.
- **Technologies:** Ruby on Rails, Hotwire, PostgreSQL, Docker

## AI and automation

### Account operations with AI agents

*In production · private project*

- **Need:** use AI agents in account operations without giving them the power to execute.
- **Solution:** the agent proposes the change, a person approves and the system executes.
- **Technical highlights:** idempotent execution, append-only audit log and MCP server.
- **Technologies:** Ruby on Rails, PostgreSQL, Solid Queue, MCP, Google and Slack APIs

### Marketing content platform

*In development · private project*

- **Need:** plan and produce posts for several brands while following compliance rules.
- **Solution:** AI content generation, a check on every piece and review before use.
- **Technical highlights:** brand isolation, validated AI output and cost tracking.
- **Technologies:** Ruby on Rails, Hotwire, PostgreSQL, Claude API, S3

### Clinical report automation

*Private client*

- **Need:** reduce the manual work of formatting reports.
- **Solution:** coded dictation becomes formatted drafts, always reviewed by a professional.
- **Technical highlights:** the text comes from deterministic rules. AI is optional and only flags points for review.
- **Technologies:** Ruby on Rails, PostgreSQL, Prawn, Claude API

### Email gateway for AI workflows

*Private client*

- **Need:** connect a mailbox to an AI application securely.
- **Solution:** service that receives messages, calls the application and replies in the same thread, with human approval.
- **Technical highlights:** signed requests, encrypted data and restricted outbound traffic.
- **Technologies:** Go, PostgreSQL, Gmail API, Docker

## Open source

Unofficial clients with no runtime dependencies beyond each language's standard library.

| Project | What it is for | Language |
|---|---|---|
| Clicksign: [Ruby](https://github.com/djosino/clicksign-ruby-sdk), [Java](https://github.com/djosino/clicksign-java-sdk), [Python](https://github.com/djosino/clicksign-python-sdk) | Envelopes, documents, signers and webhooks for electronic signatures | Ruby, Java, Python |
| [PagBank](https://github.com/djosino/pagbank-ruby-sdk) | Plans, subscriptions and recurring payments. No published release yet | Ruby |
| [Enel X](https://rubygems.org/gems/enel-ruby-sdk) | Partner API integration | Ruby |

## Websites and infrastructure

- **Healthcare website:** institutional WordPress site with a custom theme and conversion tracking.
- **Product landing page:** lightweight page with a savings simulator, in HTML, CSS and JavaScript.
- **Guest Wi-Fi portal:** identifies visitors before granting internet access, with Node.js, PostgreSQL and RADIUS.
- **Server monitoring:** metrics and alerts for containerized applications.
