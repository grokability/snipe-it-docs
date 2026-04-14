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
To authenticate against the Snipe-IT API, you'll need to pass an `Authorization`,  `Accept: application/json` and `Content-Type: application/json` header with every request.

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
      "code": "$accessToken = 'MY-AWESOME-API-KEY';\n\n$response = $client->request('GET', '/api/users', [\n    'headers' => [\n        'Accept' => 'application/json',\n        'Content-Type' => 'application/json',\n        'Authorization' => 'Bearer '.$accessToken,\n    ],\n]);",
      "language": "php"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "Be sure to include BOTH the Content-Type AND Accept headers with your request!",
  "body": "If your API request returns a login page (or any HTML page) and you're certain you're passing the Bearer token correctly in the `Authorization` header, double-check that you are passing ***both*** the `Content-Type` ***and*** `Accept` headers, and that the value of those headers is `application/json`."
}
[/block]