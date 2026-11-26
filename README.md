# NOVA Commerce AI

An n8n email support workflow for a sample Jordan-based electronics and accessories store. The project connects Gmail, Google Gemini, and Google Sheets to answer customer inquiries using configured store data and create support tickets.

## What is included

- `NOVA - MASTER WORKFLOW.json` — Gmail-triggered workflow with JavaScript email-field extraction, an AI Agent, Google Gemini Chat Model, Simple Memory, Google Sheets lookup tools for orders, products, and customers, a support-ticket creation tool, a Gmail response node, and an AI error response path.
- `NOVA - ERROR HANDLER.json` — Error Trigger connected to a Google Sheets append-row node for error logging.
- `screenshots/` — Screenshots of the workflows, node configuration, sample database sheets, execution history, and example email responses.

## Workflow overview

The main workflow receives an email through Gmail, extracts message fields, and passes the message body to the AI Agent. The agent is connected to the Gemini model, Simple Memory, and Google Sheets tools. Its configured instructions support Arabic and English responses, direct product and order lookups to the connected sheets, and creation of a support ticket when appropriate. The success path sends an email through Gmail; the AI Agent error output is connected to a Respond to Webhook node.

The separate error workflow starts with an Error Trigger and appends error fields to a Google Sheets sheet. In the exported main workflow, its error-workflow setting references this handler.

## Google Sheets data

The screenshots show five sheets in the sample `NOVA_COMMERCE_DATABASE` spreadsheet:

| Sheet | Visible fields / purpose |
|---|---|
| Customers | Customer ID, name, email, phone, city, status, and creation date |
| Products | Product ID, name, category, description, price, stock quantity, active status, and creation date |
| Orders | Order ID, customer ID, order date, total, order status, payment status, and shipping address |
| Tickets | Ticket ID, customer and order IDs, issue type, description, priority, status, creation date, and assignee |
| Error Logs | Timestamp, workflow name, execution ID, failed node, and error message |

## Screenshots

### Workflow and node configuration

![Main workflow](screenshots/master-workflow.png)

![Execution history](screenshots/execution-history.png)

![AI Agent configuration](screenshots/ai-agent.png)

![Gemini model configuration](screenshots/gemini-model.png)

![JavaScript email extraction](screenshots/javascript-code.png)

![Gmail send configuration](screenshots/gmail-send-settings.png)

### Sample database sheets

![Customers sheet](screenshots/database-customers.png)

![Products sheet](screenshots/database-products.png)

![Orders sheet](screenshots/database-orders.png)

![Tickets sheet](screenshots/database-tickets.png)

![Error Logs sheet](screenshots/database-error-logs.png)

### Example responses and error workflow

![Example email response requesting a customer ID](screenshots/gmail-response.png)

![Example email response with product information](screenshots/gmail-response-2.png)

![Error handler workflow](screenshots/error-handler.png)

## Setup notes

Import the two workflow JSON files into an n8n instance, then select or configure your own Gmail, Google Gemini, and Google Sheets credentials and verify the spreadsheet and sheet references before running. The exports contain credential references, not usable credentials. The sample screenshots include demonstration customer and order information; replace sample data before using this project with real customers.

The workflow relies on the configured n8n integrations and connected spreadsheet. The screenshots document the displayed configuration and sample runs; they do not guarantee behavior in another n8n instance.
