---
title: Backups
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
Snipe-IT comes with a GUI-based and command line based backup utility. You can generate or download a backup in `Admin > Backups` through the web interface:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/cece726-Screen_Shot_2017-12-11_at_9.59.08_PM.png",
        "Screen Shot 2017-12-11 at 9.59.08 PM.png",
        2518,
        1460,
        "#f1f5f5"
      ]
    }
  ]
}
[/block]
... or you can use the command line tool:
[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:backup",
      "language": "shell"
    }
  ]
}
[/block]
The Snipe-IT Backup utility will create a **SQL dump of your database** along with **any images or file attachments** you have uploaded, and zip them up with a timestamp.

For information on automating these backups to run periodically, see the [documentation on configuring alerts and backups](/docs/configuring-alerts-backups).