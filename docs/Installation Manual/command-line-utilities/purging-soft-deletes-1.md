---
title: Purging Soft-Deletes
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
If for some reason, you need to wipe out your database tables and start over, we have a command-line utility that will blow out your database tables so that you can run the [Pre-Flight & Setup](doc:pre-flight-setup) again. 
[block:callout]
{
  "type": "danger",
  "title": "IMPORTANT:",
  "body": "This will destroy ALL of your database data and cannot be undone. Use this tool wisely, and make a backup of your database beforehand."
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:paveit",
      "language": "shell"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "NOTE:",
  "body": "You MUST clear your browser cookies after paving the database."
}
[/block]