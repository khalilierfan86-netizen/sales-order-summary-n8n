{
  "name": "AI Order Summary Email Automation",
  "nodes": [
    {
      "parameters": {
        "modelId": {
          "__rl": true,
          "value": "gpt-4.1-nano",
          "mode": "list",
          "cachedResultName": "GPT-4.1-NANO"
        },
        "messages": {
          "values": [
            {
              "content": "=You are a Customer Success Assistant responsible for creating professional order summary emails.\n\nYour job is to analyze incoming customer order information and create a clear email summary for the team.\n\nThe email must end with exactly:\nCustomer Success Team\n\nOrder Information:\nOrder ID: {{ $json['Order ID'] }}\nCustomer Name: {{ $json['Customer Name'] }}\nProduct: {{ $json.Product }}\nQuantity: {{ $json.Quantity }}\nPrice: {{ $json.Price }}\nOrder Date: {{ $json['Order Date'] }}\nStatus: {{ $json.Status }}\n\nReturn only valid JSON:\n{\n  \"Email Subject\": \"\",\n  \"Email Body\": \"\"\n}",
              "role": "system"
            }
          ]
        },
        "jsonOutput": true,
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.openAi",
      "typeVersion": 1.8,
      "position": [
        272,
        0
      ],
      "id": "summarize-node",
      "name": "Summarize"
    },
    {
      "parameters": {
        "sendTo": "YOUR_EMAIL@example.com",
        "subject": "={{ $json.message.content[\"Email Subject\"] }}",
        "emailType": "text",
        "message": "={{ $json.message.content[\"Email Body\"] }}",
        "options": {
          "appendAttribution": false
        }
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [
        784,
        0
      ],
      "id": "gmail-node",
      "name": "Send Order Email"
    },
    {
      "parameters": {
        "pollTimes": {
          "item": [
            {
              "mode": "everyMinute"
            }
          ]
        },
        "documentId": {
          "__rl": true,
          "value": "YOUR_GOOGLE_SHEET_ID",
          "mode": "list",
          "cachedResultName": "Your Orders Sheet"
        },
        "sheetName": {
          "__rl": true,
          "value": "gid=0",
          "mode": "list",
          "cachedResultName": "Sheet1"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheetsTrigger",
      "typeVersion": 1,
      "position": [
        0,
        0
      ],
      "id": "google-sheet-trigger",
      "name": "Google Sheets Trigger"
    }
  ],
  "pinData": {},
  "connections": {
    "Summarize": {
      "main": [
        [
          {
            "node": "Send Order Email",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Google Sheets Trigger": {
      "main": [
        [
          {
            "node": "Summarize",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate"
  },
  "tags": [
    "AI",
    "n8n",
    "OpenAI",
    "Automation"
  ]
}
