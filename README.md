# n8n lead responder

An n8n workflow that answers inbound lead emails in under a minute. It is a cleaned-up template of the pattern I use in client projects (for example [lead replies for property leasing](https://ricardo.elevateops-io.com/projects/domari/)). It contains no client data and no credentials.

## What it does

1. **New lead email**: Gmail trigger, checks the inbox every minute for enquiry emails.
2. **Extract lead with LLM**: sends the email text to an LLM (via OpenRouter) and gets back JSON: name, email, phone, interest, and whether it is a real lead.
3. **Is it a lead?**: drops newsletters, spam and other non-leads.
4. **Already in sheet?** and **New lead only**: looks the email address up in a Google Sheet, so a person who writes twice is only handled once.
5. **Log lead**: appends the lead to the sheet.
6. **Write reply with LLM** and **Reply to lead**: writes a short reply that asks one question to book a call, and sends it in the same Gmail thread.
7. **Alert the team**: posts the lead and its details in a Slack channel, so a person can take over.

```
Gmail trigger → LLM extract → lead? → duplicate check → log → LLM reply → Gmail reply → Slack alert
```

## Setup

1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Create credentials and select them in the nodes: Gmail OAuth2, Google Sheets OAuth2, Slack, and a Header Auth credential for OpenRouter (`Authorization: Bearer <your key>`).
3. Create a Google Sheet with a tab `Leads` and the columns `name, email, phone, interest, is_lead, threadId, messageId, received`. Put its URL in the two Google Sheets nodes.
4. Adjust the Gmail search (`subject:(enquiry OR inquiry OR anfrage)`), the Slack channel and the reply prompt to your business.
5. Test with a manual run, then activate.

## Ideas to extend it

- Send an SMS as well (Twilio or Quo) when the lead gave a phone number.
- Look up availability or prices in your CRM before the reply is written.
- Route by interest to different team members.

## License

MIT
