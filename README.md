# Auto-qualification-AI-agent-workflow-
✅ How this workflow runs (brief)  A new lead from the Facebook Lead form Aarush developers properties triggers the workflow.  Split In Batches ensures row-wise processing.  OpenAI - Lead Qualify evaluates and returns a JSON with score and summary.  IF checks score >= 7:  Yes: create/update HubSpot contact → send WhatsApp alert 




{
  "name": "Aarush Developers - Facebook Leads → AI Qualify → HubSpot + WhatsApp Alert + Nurture",
  "nodes": [
    {
      "parameters": {
        "operation": "listen",
        "page": "Aarush Facebook Page",
        "formName": "Aarush developers properties"
      },
      "id": "1",
      "name": "Facebook Lead Ads Trigger",
      "type": "n8n-nodes-base.facebookLeadAdsTrigger",
      "typeVersion": 1,
      "position": [200, 250],
      "credentials": {
        "facebookLeadAdsApi": "Your Facebook Lead Ads Credential"
      }
    },
    {
      "parameters": {
        "operation": "read",
        "sheetId": "YOUR_LOG_SHEET_ID",
        "range": "Leads!A:F"
      },
      "id": "2",
      "name": "Google Sheets - Log (optional)",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 3,
      "position": [1100, 680],
      "credentials": {
        "googleApi": "Your Google Sheets Credential"
      }
    },
    {
      "parameters": {
        "operation": "chat",
        "model": "gpt-3.5-turbo",
        "messages": [
          {
            "role": "system",
            "content": "You are a real estate lead qualification assistant. Be concise, score urgency and fit, and return valid JSON."
          },
          {
            "role": "user",
            "content": "Input lead details:\nName: {{$json[\"name\"]}}\nEmail: {{$json[\"email\"]}}\nPhone: {{$json[\"phone\"]}}\nBudget: {{$json[\"budget\"]}}\nLocation preference: {{$json[\"location_preference\"]}}\nTimeline: {{$json[\"timeline\"]}}\n\nTask: Evaluate and return JSON only with keys: name, email, phone, score (1-10), budget_fit (yes/no), timeline_urgency (high/medium/low), recommended_followup, short_summary.\nScore should reflect purchase intent and fit with budget/timeline."
          }
        ],
        "options": {}
      },
      "id": "3",
      "name": "OpenAI - Lead Qualify",
      "type": "n8n-nodes-base.openAi",
      "typeVersion": 1,
      "position": [450, 250],
      "credentials": {
        "openAiApi": "Your OpenAI Credential"
      }
    },
    {
      "parameters": {
        "conditions": {
          "number": [
            {
              "value1": "={{ $json[\"score\"] }}",
              "operation": "largerEquals",
              "value2": 7
            }
          ]
        }
      },
      "id": "4",
      "name": "IF - Qualified?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 1,
      "position": [650, 250]
    },
    {
      "parameters": {
        "operation": "createOrUpdate",
        "resource": "contact",
        "updateFields": {
          "properties": [
            {
              "property": "firstname",
              "value": "={{$json[\"name\"]}}"
            },
            {
              "property": "email",
              "value": "={{$json[\"email\"]}}"
            },
            {
              "property": "phone",
              "value": "={{$json[\"phone\"]}}"
            },
            {
              "property": "lead_score",
              "value": "={{$json[\"score\"]}}"
            },
            {
              "property": "lead_source",
              "value": "Facebook Lead Ads"
            },
            {
              "property": "notes",
              "value": "={{$json[\"short_summary\"]}}"
            }
          ]
        }
      },
      "id": "5",
      "name": "HubSpot - Create/Update Contact",
      "type": "n8n-nodes-base.hubspot",
      "typeVersion": 1,
      "position": [900, 150],
      "credentials": {
        "hubspotApi": "Your HubSpot Credential"
      }
    },
    {
      "parameters": {
        "requestMethod": "POST",
        "url": "https://api.twilio.com/2010-04-01/Accounts/{{ $credentials.twilioApi.accountSid }}/Messages.json",
        "authentication": "basicAuth",
        "basicAuth": "={{$credentials.twilioApi.accountSid + ':' + $credentials.twilioApi.authToken}}",
        "bodyParametersUi": {
          "parameter": [
            {
              "name": "To",
              "value": "whatsapp:+919999489994"
            },
            {
              "name": "From",
              "value": "whatsapp:{{ $credentials.twilioApi.fromNumber }}"
            },
            {
              "name": "Body",
              "value": "={{`🔥 NEW HOT LEAD 🔥\n\nName: ${$json[\"name\"]}\nPhone: ${$json[\"phone\"]}\nBudget: ${$json[\"budget\"]}\nLocation: ${$json[\"location_preference\"]}\nScore: ${$json[\"score\"]}/10\n\nOpen HubSpot for details.`}}"
            }
          ]
        },
        "options": {}
      },
      "id": "6",
      "name": "WhatsApp Alert (Twilio)",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 1,
      "position": [1100, 150],
      "credentials": {
        "twilioApi": "Your Twilio Credential"
      }
    },
    {
      "parameters": {
        "operation": "append",
        "sheetId": "YOUR_LOG_SHEET_ID",
        "range": "Leads!A:F",
        "options": {},
        "valueInputMode": "RAW",
        "data": [
          {
            "columns": [
              "={{$json[\"name\"]}}",
              "={{$json[\"email\"]}}",
              "={{$json[\"phone\"]}}",
              "={{$json[\"budget\"]}}",
              "={{$json[\"score\"]}}",
              "={{$now}}"
            ]
          }
        ]
      },
      "id": "7",
      "name": "Google Sheets - Append Log",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 3,
      "position": [1300, 250],
      "credentials": {
        "googleApi": "Your Google Sheets Credential"
      }
    },
    {
      "parameters": {
        "operation": "send",
        "to": "={{$json[\"email\"]}}",
        "subject": "Thanks for your interest in Aarush Developers properties",
        "text": "={{`Hi ${$json[\"name\"]},\n\nThanks for contacting Aarush Developers. We received your interest for properties in ${$json[\"location_preference\"]} with budget ${$json[\"budget\"]}. One of our experts will reach out to you soon. If you'd like immediate assistance, reply to this email or call us at +91 99994 89994.\n\nBest,\nAarush Developers Team`}}"
      },
      "id": "8",
      "name": "Gmail - Acknowledge Lead",
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 1,
      "position": [900, 350],
      "credentials": {
        "gmailOAuth2": "Your Gmail Credential"
      }
    },
    {
      "parameters": {
        "operation": "send",
        "to": "={{$json[\"email\"]}}",
        "subject": "We’ll keep you updated — Aarush Developers",
        "text": "={{`Hi ${$json[\"name\"]},\n\nThanks for your interest in properties at ${$json[\"location_preference\"]}. We'll send you curated options soon. Meanwhile, if you have questions or a preferred time to talk, reply to this mail.\n\nRegards,\nAarush Developers`}}"
      },
      "id": "9",
      "name": "Gmail - Nurture Email",
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 1,
      "position": [900, 550],
      "credentials": {
        "gmailOAuth2": "Your Gmail Credential"
      }
    },
    {
      "parameters": {
        "mode": "fixed",
        "batchSize": 1
      },
      "id": "10",
      "name": "Split In Batches (1)",
      "type": "n8n-nodes-base.splitInBatches",
      "typeVersion": 1,
      "position": [250, 450]
    },
    {
      "parameters": {},
      "id": "11",
      "name": "NoOp - Loop",
      "type": "n8n-nodes-base.noOp",
      "typeVersion": 1,
      "position": [1500, 300]
    },
    {
      "parameters": {
        "operation": "delayByExpression",
        "mode": "delay",
        "waitTime": "={{ 7 * 24 * 60 * 60 * 1000 }}",
        "expression": ""
      },
      "id": "12",
      "name": "Delay - 7 days",
      "type": "n8n-nodes-base.delay",
      "typeVersion": 1,
      "position": [1150, 640]
    }
  ],
  "connections": {
    "Facebook Lead Ads Trigger": {
      "main": [
        [
          {
            "node": "Split In Batches (1)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Split In Batches (1)": {
      "main": [
        [
          {
            "node": "OpenAI - Lead Qualify",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenAI - Lead Qualify": {
      "main": [
        [
          {
            "node": "IF - Qualified?",
            "type": "main",
            "index": 0
          },
          {
            "node": "Google Sheets - Append Log",
            "type": "main",
            "index": 0
          },
          {
            "node": "Gmail - Acknowledge Lead",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "IF - Qualified?": {
      "main": [
        [
          {
            "node": "HubSpot - Create/Update Contact",
            "type": "main",
            "index": 0
          },
          {
            "node": "WhatsApp Alert (Twilio)",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Delay - 7 days",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HubSpot - Create/Update Contact": {
      "main": [
        [
          {
            "node": "WhatsApp Alert (Twilio)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "WhatsApp Alert (Twilio)": {
      "main": [
        [
          {
            "node": "NoOp - Loop",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Delay - 7 days": {
      "main": [
        [
          {
            "node": "Gmail - Nurture Email",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Gmail - Nurture Email": {
      "main": [
        [
          {
            "node": "Google Sheets - Append Log",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Google Sheets - Append Log": {
      "main": [
        [
          {
            "node": "NoOp - Loop",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}


