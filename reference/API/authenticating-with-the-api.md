---
title: Authenticating With the API
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
To authenticate against the Snipe-IT API, you'll need to pass an `Authorization` header with each request and `Accept: application/json` header with every request.

It should look something like this, if your API key were `MY-AWESOME-API-KEY`:
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Value",
    "0-0": "`Authorization`",
    "0-1": "`Bearer MY-AWESOME-API-KEY`",
    "1-0": "`Accept`",
    "1-1": "`application/json`",
    "2-0": "`Content-Type`",
    "2-1": "`application/json`"
  },
  "cols": 2,
  "rows": 3
}
[/block]
In reality, your API Key will be much longer than that, but you get the idea.

For example, using the Guzzle library:
[block:code]
{
  "codes": [
    {
      "code": "$accessToken = 'MY-AWESOME-API-KEY';\n\n$response = $client->request('GET', '/api/users', [\n    'headers' => [\n        'Accept' => 'application/json',\n        'Authorization' => 'Bearer '.$accessToken,\n    ],\n]);",
      "language": "php"
    }
  ]
}
[/block]