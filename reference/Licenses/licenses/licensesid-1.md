---
title: /licenses/:id
excerpt: ''
api:
  file: snipe-it-rest-api.json
  operationId: licensesid-1
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
[block:callout]
{
  "type": "warning",
  "body": "Although the GET payload uses `product_key` in the results, you will want to use the `serial` field when sending POST/PUT/PATCH requests to the licenses endpoint.",
  "title": "NOTE:"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "$.get('http://yoursite.com/test/' + id, function(data) {\n    console.log(data);\n});",
      "language": "javascript"
    }
  ]
}
[/block]