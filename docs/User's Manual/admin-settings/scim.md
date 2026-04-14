---
title: SCIM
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
To enable SCIM support, you first need to generate an API key for a Superuser. As a superuser, go to the user menu near the upper-right, and choose "Manage API keys." Click "Create New Token." Copy the token and paste that in as a "Bearer Token" on your SCIM client's configuration pages.

The SCIM client will be able to create users from your directory, and Snipe-IT will try to map every field it can to the appropriate field within Snipe-IT.

The Snipe-IT SCIM URL will be https://your_servername/scim/v2
[block:api-header]
{
  "title": "Fields that Snipe-IT Cannot Handle (yet)"
}
[/block]
 - displayName
 - externalId
 - Mobile Phone Number
 - Manager

[block:api-header]
{
  "title": "Unsupported HTTP Verbs"
}
[/block]
`DELETE` is not supported by the underlying library yet