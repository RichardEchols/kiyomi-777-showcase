# Kiyomi 7.7.7 Showcase

**AI business delivery system for building and operating practical business workflows.**

Kiyomi 7.7.7 is a proprietary RMDW AI product built by Richard Echols. This public repository is a product brief and architecture showcase. It documents the system, implementation approach, and business use cases without exposing the private source code, prompts, credentials, customer data, or internal delivery playbooks.

## Product Summary

Kiyomi 7.7.7 is designed to help a business move from "we should use AI" to a working AI-assisted operating layer. It focuses on the parts business owners actually need:

- A live website or landing page.
- Lead capture and intake.
- Payment and checkout setup.
- Google Workspace and business-tool wiring.
- CRM and customer inquiry flow.
- Reporting and dashboards.
- AI agents and repeatable workflow automation.
- Owner-facing runbooks and training.

## System Shape

Kiyomi is organized as an implementation system rather than a single chatbot.

```mermaid
flowchart LR
  A["Business Owner"] --> B["Kiyomi Setup Flow"]
  B --> C["Website / Landing Page"]
  B --> D["Lead Capture + CRM"]
  B --> E["Payments + Checkout"]
  B --> F["Google Workspace + Business Tools"]
  B --> G["Agent Workflows"]
  G --> H["Reports, Follow-ups, Automations"]
```

## Modules

- **Launch Kit**: Website or landing page build and deployment.
- **Content Engine**: Content workflow, voice profile, and publishing support.
- **Connector Pack**: Account setup and verification for common business tools.
- **Intake + CRM**: Inquiry capture, lead routing, and customer records.
- **Reporting Agent**: Revenue, funnel, and operational reporting.
- **Agent Lab**: Custom assistants, commands, and scheduled workflows.
- **Operator Training**: Plain-language usage guide for the business owner.
- **Lead Generator**: Prospect discovery and first-message drafting.
- **Sales Closer**: Pipeline, proposal, and follow-up workflow.
- **ROI Dashboard**: Proof layer for pipeline, revenue, and automation savings.
- **Workshop**: Turn repeatable owner tasks into reusable AI workflows.

## Why It Matters

Many businesses do not need another AI demo. They need a working system that captures leads, responds to customers, organizes work, produces reporting, and keeps the owner from drowning in manual tasks.

Kiyomi 7.7.7 is the internal product architecture behind that kind of implementation.

## Status

- Source code: private / proprietary.
- Public purpose: product brief, architecture, and portfolio proof.
- Built by: Richard Echols, RMDW AI.

## Links

- RMDW AI: https://rmdw.ai
- Kiyomi Product Lab: https://kiyomibot.ai
- GitHub profile: https://github.com/RichardEchols

