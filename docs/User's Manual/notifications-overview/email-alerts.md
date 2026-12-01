---
title: Email Alerts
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
      slug: configuring-alerts-backups
      title: Configuring Alerts & Backups
    - type: basic
      slug: notifications
      title: Notifications
---
Snipe-IT comes with several email alert options which can be run manually via command line, or more typically on a cron job (Linux) or scheduled task (IIS).

Most of these settings are managed in Settings > Notifications, however self-hosted users will need to [set up a cron job to trigger the alerts](doc:configuring-alerts-backups). 

<Image align="center" width="100%" src="https://files.readme.io/67019c3-Screen_Shot_2018-05-18_at_6.34.57_PM.png" />

## Expiring Alerts

An expiring items alert will be sent when/if there are assets those warranties are about to expire, or if you have licenses that are about to reach their expired date. 

## Inventory Alerts

Inventory alerts will be triggered when an accessory, consumable or component is reaching the inventory threshold specified in your settings. 

## Expected Checkin Alerts

Expected checkin alerts will fire if an asset is at or approaching the date that was specified as the expected checkin.

## Audit Due / Overdue Alerts

Audit Due / Overdue Alerts will provide a list of assets that are due or overdue for auditing based on the Audit Threshold set in Admin Settings > Notifications.

## Upcoming audit emails

To send the audit email manually, run this command from your Snipe-IT directory:

```bash
php artisan snipeit:upcoming-audits
```

![](https://files.readme.io/4acb4ad52cb5869cfb1f5fb268ec0d52a509530c6e727f6c12e51295cea7c16a-frame_generic_light-23.png)

![](https://files.readme.io/3341e5bdeb6f2fde29d0d4df3c0c8cb9d035459999d427c8f22d7be769bb1b05-frame_generic_light-24.png)

## Acceptance reminder emails

To re-send emails to all users who have not yet [accepted their items](/docs/requiring-acceptance), run the following command from your Snipe-IT directory:

```bash
php artisan snipeit:acceptance-reminder
```

![](https://files.readme.io/9d712d91f7de222e7012428f801e61944297451e240f13daaca3e3b8cb304ccc-frame_generic_light-18.png)

To send reminders from the web app, open **Unaccepted Items** in the sidebar. Select the checkouts you want to follow up on and choose **Send reminder** from the bulk actions. You can also send a reminder from the user detail page.

To automate reminders from an integration, use `POST /api/v1/unaccepted-acceptances/send-reminders` with an `ids` array of acceptance record IDs. An omitted or empty `ids` array sends reminders for all eligible records, so pass an explicit list when you want to limit the recipients.

![](https://files.readme.io/6bdb0f6bbb658cf438831d86a83f7acbe95de85f7da045e334e521f924a769ee-frame_generic_light-21.png)
