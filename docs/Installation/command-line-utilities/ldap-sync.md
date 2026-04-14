---
title: LDAP Sync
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
      slug: ldap-sync-login
      title: LDAP Sync & Login
---
You can set up a cron to automatically sync LDAP users using the following:
[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:ldap-sync {--location=} {--location_id=} {--summary}",
      "language": "shell"
    }
  ]
}
[/block]
`location` and `location_id` are optional.

So for example, if you know the location_id of the location you're trying to add the users to, you could use:

[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:ldap-sync --location_id=1 --summary",
      "language": "shell"
    }
  ]
}
[/block]
Or if you know the name of the location, you could use:
[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:ldap-sync --location=Queens --summary",
      "language": "shell"
    }
  ]
}
[/block]
See the [full documentation on LDAP Syncing](doc:ldap-sync-login) for more information.
[block:callout]
{
  "type": "info",
  "title": "For Hosted Snipe-IT Customers",
  "body": "If you need to set up an LDAP sync cron job on the hosted platform, just shoot us an email at [support@snipeitapp.com](mailto:support@snipeitapp.com) and we'll get you sorted. :)"
}
[/block]