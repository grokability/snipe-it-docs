---
title: Overview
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
The Snipe-IT JSON REST API allows you to perform most of the same actions through your own tools as you can through the web interface. 
[block:callout]
{
  "type": "warning",
  "body": "In this documentation, whenever you see the API explorer with a button say thats \"Try It\", go ahead and try it! The API explorer live-queries a demo database attached to [the development demo](https://develop.snipeitapp.com). You'll be able to add, edit, update and delete right from the API explorer.",
  "title": "Try the API Explorer"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/dec83a0-alive.jpg",
        "alive.jpg",
        600,
        338,
        "#323033"
      ],
      "sizing": "full"
    }
  ]
}
[/block]
**Since the API Explorer talks to the live development database, you CAN (and probably) will occasionally break some stuff as you're playing around.** 

Deleting a location with associated assets, etc, will almost surely break stuff because we haven't added the sanity checks into the backend API controllers yet. **Don't sweat that for now** - we can always reset the database if it becomes too much of a mess. We'll have all of those issues fixed before v4 is released. 

If you'd like to be logged into the development demo at the same time as you play with the API Explorer to see your changes reflect through the Web UI, use the username `admin` and the password `password`.

This documentation (and the API itself) is still under development, so some things may not work exactly as expected, or we may not have code examples and sample responses for everything just yet. Please be patient. As we continue to develop the API, we are updating the documentation.
[block:api-header]
{
  "type": "basic",
  "title": "Philosophy"
}
[/block]
Our philosophy on HTTP status codes is that as long as the pipe (the http request itself) is sound, the API should return a` 200 OK` status code. We realize that some very smart people have a very different philosophy, but in general we want the HTTP status code to describe the state of the resource endpoint, with the actual status of the transaction returned in the JSON payload. 

For example, if you made a valid HTTP request to retrieve an asset that doesn't exist, we'll return a 200 OK, with the following payload:
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"status\": \"error\",\n  \"messages\": \"Asset does not exist.\"\n}",
      "language": "json",
      "name": "200 OK JSON Response"
    }
  ]
}
[/block]
Likewise, if you try to update a resource, but you don't provide all of the required information, we'll respond with validation errors in the `messages` section of the response:

[block:code]
{
  "codes": [
    {
      "code": "{\n  \"status\": \"error\",\n  \"messages\": {\n    \"model_id\": [\n      \"The selected model id is invalid.\"\n    ],\n    \"status_id\": [\n      \"The selected status id is invalid.\"\n    ]\n  }\n}",
      "language": "json"
    }
  ]
}
[/block]