# Lead conversation and call booking automation

**Platform:** n8n

Handles prospect replies, call bookings and cancellations for an agency.

![Workflow](screenshot.png)

## How it works

1. A reply form loads the conversation history from Airtable, generates a response and checks whether the prospect wants a live call.
2. Call requests update Airtable and alert Slack; other replies keep the conversation going.
3. A Calendly booking webhook finds the lead, writes a pre-call brief, updates or creates the record and posts the brief to Slack.
4. A cancellation webhook sends a Slack alert.

**Tools:** n8n Forms, Airtable, Google Generative Language API, Calendly, Slack, custom code

**Note:** The screenshot shows part of the canvas.
