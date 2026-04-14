---
title: User Inventory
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
Snipe-IT offers an optional command line utility for sending out emails to your users that have items checked out to them, to remind them of what has been issued to them. This can be useful if your auditing process is a little more information, and you ask your users to self-report whether or not all of their items are still in their possession and in working order. 

From the Snipe-IT project root directory, run:
[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:user-inventory",
      "language": "shell"
    }
  ]
}
[/block]