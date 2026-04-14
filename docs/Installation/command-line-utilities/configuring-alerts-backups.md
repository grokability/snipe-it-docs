---
title: Configuring Alerts & Backups
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: email-alerts
      title: Email Alerts
---
Starting from Snipe-IT v3.0, all automated tasks are handled via the scheduler. To set a cron job to run every minute to ping the scheduler:
[block:code]
{
  "codes": [
    {
      "code": "* * * * * /path/to/php /path/to/artisan schedule:run >> /dev/null 2>&1",
      "language": "shell"
    }
  ]
}
[/block]
The scheduler already knows how often it should trigger the individual tasks, because of this code in the Console Kernel:
[block:code]
{
  "codes": [
    {
      "code": "$schedule->command('snipeit:expiring-alerts')->daily();\n$schedule->command('snipeit:inventory-alerts')->daily();\n$schedule->command('snipeit:backup')->weekly();\n$schedule->command('backup:clean')->daily();\n$schedule->command('snipeit:expected-checkin')->daily();\n$schedule->command('snipeit:upcoming-audits')->daily();\n$schedule->command('auth:clear-resets')->everyFifteenMinutes();",
      "language": "php"
    }
  ]
}
[/block]
So basically, the scheduler will figure out whether or not it needs to trigger any of these tasks, so that you only need to set one cron job task instead of multiple tasks. 
[block:api-header]
{
  "type": "basic",
  "title": "Alert Preferences"
}
[/block]
You can specify the level of inventory and time range that should start to trigger alerts in Admin > General Settings.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/QMx28s5cRZyuLlnCNhaE_Screen%20Shot%202016-06-09%20at%203.43.28%20AM.png",
        "Screen Shot 2016-06-09 at 3.43.28 AM.png",
        "1458",
        "350",
        "#0c74ac",
        ""
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Bypassing the Scheduler"
}
[/block]
To set up cron jobs separately for expiring asset/license alerts for whatever reason (maybe you want to run your tasks more or less often than the scheduler expects to run tasks), you can still invoke the tasks individually.

If you wish to be reminded via email when your assets are about to reach EOL, or when your licenses are expiring, make sure you have an alert email address listed in `Admin > Settings`.

To set up the cron to run every day, set up your crontab as:
[block:code]
{
  "codes": [
    {
      "code": "@daily /path/to/php /path/to/your/snipe-it/artisan snipeit:expiring-alerts",
      "language": "shell",
      "name": "cron"
    }
  ]
}
[/block]
To set it to run every week, use:
[block:code]
{
  "codes": [
    {
      "code": "@weekly /path/to/php /path/to/your/snipe-it/artisan snipeit:expiring-alerts",
      "language": "shell",
      "name": "cron"
    }
  ]
}
[/block]
Or to set your backups to daily instead of weekly:
[block:code]
{
  "codes": [
    {
      "code": "@daily /path/to/php /path/to/your/snipe-it/artisan snipeit:backup",
      "language": "text",
      "name": "cron"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Running Commands Directly"
}
[/block]
While there's not normally much reason to invoke the alerts commands manually, if you need to do so (for example from another script, or for testing purposes), run them via the command line from your Snipe-IT project root like this:
[block:code]
{
  "codes": [
    {
      "code": "/path/to/php artisan snipeit:backup\n/path/to/php artisan backup:clean\n/path/to/php artisan snipeit:expiring-alerts\n/path/to/php artisan snipeit:inventory-alerts\n/path/to/php artisan snipeit:expected-checkin\n/path/to/php artisan snipeit:user-inventory\n/path/to/php artisan snipeit:upcoming-audits\n/path/to/php artisan auth:clear-resets",
      "language": "shell"
    }
  ]
}
[/block]