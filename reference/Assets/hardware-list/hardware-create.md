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
  robots: noindex
next:
  description: ''
---
python example:

```python
import requests

# Set your server info
url = 'https://your-server/api/v1/hardware'
# Create the headers with your auth token
headers = { 'Content-Type: application/json', 'Authorization: Bearer YOUR-API-TOKEN' }
# Create a payload with the required fields
payload = { 'asset_tag': 'SNIPE-IT-RULES', 'status_id': 1, 'model_id': 1 }

# Send the request and grab the response as a variable
response = requests.post(url, headers=headers, json=payload)

# print out the response, or you can do something meaningful with it.
print(response)
```
