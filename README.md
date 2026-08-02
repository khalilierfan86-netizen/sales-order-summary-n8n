# AI Sales Order Summary Automation with n8n

An AI-powered workflow built with n8n that automatically summarizes customer orders and sends professional email notifications.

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

1. Import workflow.json into n8n
2. Add your own credentials:
   - OpenAI API Key
   - Google Sheets OAuth
   - Gmail OAuth

3. Connect your own Google Sheet


## Example Output

Subject:
New Customer Order Received

Body:
Customer details and order summary...


## Security

API keys and personal credentials are not included.
