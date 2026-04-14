---
title: /settings/backups/download/:file
excerpt: ''
api:
  file: snipe-it-rest-api-defunct.json
  operationId: backupsdownloadfile
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Downloads a specified backup via API.
[block:callout]
{
  "type": "danger",
  "title": "Accept: application/zip",
  "body": "The actual MIME-type of the contents of this call will be `application/zip` - a ZIP file. Regardless of whether or not you have an `Accept` header of `application/json`"
}
[/block]