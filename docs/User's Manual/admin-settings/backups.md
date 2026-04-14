---
title: Backups
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Snipe-IT comes with a GUI-based and command line based backup utility. You can generate or download a backup in `Admin > Backups` through the web interface:

![2518](https://files.readme.io/cece726-Screen_Shot_2017-12-11_at_9.59.08_PM.png "Screen Shot 2017-12-11 at 9.59.08 PM.png")

... or you can use the command line tool:

```shell
php artisan snipeit:backup
```

The Snipe-IT Backup utility will create a **SQL dump of your database** along with **any images or file attachments** you have uploaded, and zip them up with a timestamp.

For information on automating these backups to run periodically, see the [documentation on configuring alerts and backups](/docs/configuring-alerts-backups).
