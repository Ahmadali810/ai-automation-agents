# Warranty Claim System

End-to-end warranty claim processing built in n8n for a battery manufacturer use case (AGS / Atlas Battery): a public claim form, serial-number verification against the product database, an AI eligibility assessment with a structured decision, automatic customer and management emails, claim tracking, and a daily pending-claims PDF report.

Live claim form: https://ahmadali810.github.io/ags-warranty-claim.html

![Warranty Claim System workflow](./screenshot.png)

## The problem

Warranty claims usually arrive by phone, WhatsApp and dealer visits, then sit in inboxes and registers. Staff manually check the serial number, work out whether the warranty period has expired, inform the customer, and somehow remember which claims are still pending. Every step depends on someone remembering to do it.

## How the system works

The workflow contains three connected flows (21 nodes).

### 1. Claim intake and AI decision

```mermaid
flowchart TD
    A[Claim form submission] --> B[Webhook trigger]
    B --> C[Normalize claim fields]
    C --> D[Look up serial number<br/>in product database]
    D --> E{Serial found?}
    E -- No --> F[Email customer:<br/>serial not found]
    E -- Yes --> G[AI warranty check<br/>structured decision]
    G --> H{Approved?}
    H -- No --> I[Email customer:<br/>rejection with reason]
    H -- Yes --> J[Email customer: approved]
    J --> K[Email warranty management]
    K --> L[Log claim as pending<br/>in claim register]
```

- The form collects customer and dealer details, battery model and serial number, purchase date, warranty period, invoice availability and the complaint.
- The serial number is verified against the product serial database (Google Sheets) before anything else happens. Unknown serials get an immediate reply instead of entering the queue.
- An LLM chain assesses eligibility from the claim data and the matched product record. A structured output parser forces the result into `approved` (boolean) and `reason` (string), so the rest of the workflow branches on data, not on free text.
- Approved claims notify both the customer and warranty management, then land in the claim register with status `pending`. The AI decision is an initial assessment; final approval stays with the warranty department.

### 2. Daily pending-claims report

Every morning at 8 AM a scheduled flow reads all claims still marked `pending`, builds an HTML report, converts it to PDF, and emails it to the team. Nothing pending can quietly age in a spreadsheet.

### 3. Mark claim completed

A short n8n form takes the serial number of a finished claim and updates its status to `completed`, which removes it from the next daily report. The loop closes without anyone editing the sheet by hand.

## Tools used

- **n8n** — orchestration, webhook and form triggers, scheduling, branching
- **Google Sheets** — product serial database and claim register
- **LLM chain (DeepSeek) with structured output parsing** — eligibility assessment
- **Gmail** — customer, management and report emails
- **HTML to PDF conversion** — daily pending-claims report
- **Static web form** — customer-facing claim intake with searchable product catalogue

## Setup in your own environment

1. Import `warranty-claim-system.json` into n8n. The export is sanitised: credentials, webhook IDs, spreadsheet IDs and email addresses are replaced with placeholders, so reconnect your own Google Sheets, Gmail, DeepSeek and PDF.co credentials and replace every `YOUR_*` placeholder.
2. Prepare two sheets: a product serial database (serial number, model, sale/warranty data) and a claim register with a `claim_status` column.
3. Point your claim form at the webhook and match the field names the normalization step expects.
4. Configure the LLM credential and review the eligibility prompt against your own warranty policy.
5. Keep the workflow inactive until the validation tests below pass with synthetic records.

## Limitations and production checklist

- The AI assessment supports the warranty team; it must not be the final authority on a claim. Keep human approval for edge cases and high-value claims.
- Serial lookup depends on the quality of the product database. Duplicate or mistyped serials need a manual review path.
- Add webhook authentication and duplicate-submission protection before exposing the form publicly.
- Customer emails should be reviewed for tone and legal wording before go-live.
- This project demonstrates the system pattern for the AGS use case; it is not presented as a paid client deployment.

## Suggested validation tests

- [ ] Unknown serial number receives the not-found email and is not logged
- [ ] In-warranty claim is approved, both emails sent, claim logged as pending
- [ ] Expired-warranty claim is rejected with a clear reason
- [ ] Daily report lists exactly the pending claims, PDF attached
- [ ] Completing a claim removes it from the next report
- [ ] Duplicate submission does not create two pending claims

## Security

- Never commit API keys, OAuth tokens, private webhook URLs, phone numbers or customer data.
- Use least-privilege credentials for Sheets and Gmail.
- Test with synthetic records before connecting live customers.
