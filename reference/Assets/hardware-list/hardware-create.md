---
title: /hardware
excerpt: Creates a new asset
api:
  file: snipe-it-v4-api.json
  operationId: hardware-create
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
python example:
[block:code]
{
  "codes": [
    {
      "code": "import requests\n\n# Set your server info\nurl = 'https://your-server/api/v1/hardware'\n# Create the headers with your auth token\nheaders = { 'Content-Type: application/json', 'Authorization: Bearer YOUR-API-TOKEN' }\n# Create a payload with the required fields\npayload = { 'asset_tag': 'SNIPE-IT-RULES', 'status_id': 1, 'model_id': 1 }\n\n# Send the request and grab the response as a variable\nresponse = requests.post(url, headers=headers, json=payload)\n\n# print out the response, or you can do something meaningful with it.\nprint(response)",
      "language": "python"
    }
  ]
}
[/block]