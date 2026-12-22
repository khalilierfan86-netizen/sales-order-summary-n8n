# AI Sales Order Summary Automation with n8n

An AI-powered workflow built with n8n that automatically summarizes customer orders and sends professional email notifications.

## Workflow Preview

![n8n Sales Order Summary Workflow](./Screenshot%202026-08-02%20142902.png)

## Features

- Receive new orders from Google Sheets
- Generate order summaries using OpenAI API
- Create professional email content
- Automatically send emails using Gmail

## Workflow

Google Sheets Trigger
        |
        ↓
OpenAI GPT Model
        |
        ↓
Gmail Send Email

## Technologies

- n8n
- OpenAI API
- Google Sheets API
- Gmail API

## Setup

1. Clone or download this repository:
   ```bash
   git clone https://github.com/khalilierfan86-netizen/sales-order-summary-n8n.git
   ```
2. Import `sales-summary-workflow.json` into n8n
3. Add your own credentials:
   - OpenAI API Key
   - Google Sheets OAuth
   - Gmail OAuth
4. Connect your own Google Sheet

## Example Output

Subject:
New Customer Order Received

Body:
Customer details and order summary...

## Security

API keys and personal credentials are not included.
