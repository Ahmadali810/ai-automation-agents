# Business Systems & Workflow Automation Portfolio

A practical portfolio of business-process automation systems built with n8n and connected business tools.

**Builder:** Ahmad Ali  
**Focus:** Workflow automation, operational systems, lead operations, customer communication, CRM workflows and process improvement.

I build systems that reduce repetitive admin work, improve response speed, organize operational data and make business processes easier to manage. The projects below demonstrate implementation patterns and technical problem-solving. They are not presented as paid client deployments unless explicitly stated.

**Live portfolio:** [ahmadali810.github.io](https://ahmadali810.github.io/) — three of these systems are shown working live on the page, and the warranty claim form is public at [ags-warranty-claim.html](https://ahmadali810.github.io/ags-warranty-claim.html).

## What these projects prove

- **End-to-end ownership** — intake, verification, decision, notification, tracking and reporting in one connected flow, not isolated demos. The Warranty Claim System runs three linked flows: claim decision, a daily pending-claims PDF report, and a completion form that closes the loop.
- **AI with guardrails** — language models are used where judgement helps (eligibility assessment, reply classification, support answers), with structured outputs where a decision depends on them, branching on data, and a human owning the final decision.
- **Operational data discipline** — most workflows write to a register or CRM sheet with statuses, so work is visible and follow-up does not depend on memory.
- **Honest status** — each project README states what is a prototype, what needs credentials, and what must be tested before production. Nothing here is dressed up as a client result it is not.


## Projects

| Project | Purpose | Format |
|---|---|---|
| [Roofing Lead Response & CRM](./01-roofing-lead-response-crm/) | Lead intake, qualification, customer response and CRM tracking | n8n |
| [WhatsApp Product Support](./02-whatsapp-rag-agent-sage-leather/) | Text, voice and image support with knowledge retrieval and pricing lookup | n8n |
| [Clinic Appointment Reminders](./03-appointment-booking-whatsapp-reminders/) | Appointment reminders and patient reply routing | n8n prototype |
| [Lead Scraping & Enrichment](./04-lead-scraper-enrichment/) | Lead intake, provider enrichment and spreadsheet output | n8n |
| [Email Follow-up Sequence](./05-email-followup-automation/) | Scheduled spreadsheet-driven email sequences | n8n |
| [LinkedIn Content Workflow](./06-linkedin-auto-poster/) | AI-assisted content and image preparation | n8n prototype |
| [B2B Lead Management](./07-b2b-lead-management-ai-outreach/) | SDR pipeline patterns with simulated integrations | Demonstration |
| [Vapi Voice Agent](./08-rag-voice-agent/) | Phone assistant configuration for support and lead qualification | Vapi config |
| [Attendance & Payroll](./09-salary-payroll-automation/) | Attendance aggregation and payroll reporting | n8n prototype |
| [Warranty Claim System](./10-warranty-claim-system/) | Claim form intake, serial verification, AI eligibility decision, claim tracking and daily pending-claims PDF report | n8n + web form |

## Core capabilities

- n8n workflow design, branching, webhooks and API integrations
- Google Sheets operational tracking and lightweight CRM patterns
- WhatsApp and email communication workflows
- Knowledge retrieval and AI-assisted customer support
- Voice-agent configuration and backend integration patterns
- JavaScript in n8n Code nodes, JSON mapping and workflow debugging
- Structured LLM decisions with output parsers and approval branching
- Scheduled reporting: HTML report building, PDF generation and email delivery
- Public web forms connected to n8n webhooks with field normalization

## Review and setup

Each project folder includes its export and a README covering purpose, requirements, setup, limitations and suggested test cases. Screenshots are included where available. The Vapi folder contains an assistant configuration, not an n8n workflow.

Import exports into your own environment, reconnect credentials, replace placeholders and test each branch before enabling. A valid JSON export is not proof of successful live execution.

## Status and security

- Exports are sanitized templates. Reconnect your own credentials and resource IDs.
- No project should be considered production-ready until credentials, webhook authentication, error paths, duplicate handling, privacy controls and end-to-end tests are verified.
- Synthetic data and placeholder endpoints are used in demonstration projects. Do not use demo workflows for live outreach.
- Never commit API keys, bearer tokens, private webhook URLs, personal data or customer records.

## Working approach

I start with the business process: understand current steps, identify repetitive work and failure points, map the data, build the workflow, test edge cases and document the handover. Tools support the operating process rather than being the offer itself.

## Contact

**Ahmad Ali**  
Email: vornexia4@gmail.com  
LinkedIn: [linkedin.com/in/ahmad-ali-93a75a384](https://linkedin.com/in/ahmad-ali-93a75a384)  
GitHub: [github.com/Ahmadali810](https://github.com/Ahmadali810)

Open to remote freelance, contract and operations-automation opportunities.
