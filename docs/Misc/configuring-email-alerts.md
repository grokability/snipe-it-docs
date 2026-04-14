---
title: Configuring Email Alerts
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
---
If you wish to reminded via email when your assets are about to reach EOL, or when your licenses are expiring, make sure you have an alert email address listed in `Admin > Settings`.

To set up the cron to run every day, set up your crontab as:
[block:code]
{
  "codes": [
    {
      "code": "@daily /path/to/php /path/to/your/snipe-it/artisan alerts:expiring",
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
      "code": "@weekly /path/to/php /path/to/your/snipe-it/artisan alerts:expiring",
      "language": "shell",
      "name": "cron"
    }
  ]
}
[/block]