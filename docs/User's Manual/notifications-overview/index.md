---
title: System Notifications
excerpt: An overview of all of the notifications that Snipe-IT sends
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
    - type: basic
      slug: configuring-alerts-backups
      title: Configuring Alerts & Backups
---
The primary notification methods in Snipe-IT are email notifications and Slack notifications. Most of the notifications can be turned on or off based on particular settings, but we thought it might be helpful to lay out all of the possible notifications the system generates.

Slack notifications will naturally only be sent if you have your Slack details added in Admin Settings > Slack.
[block:parameters]
{
  "data": {
    "h-0": "Notification",
    "h-1": "Type",
    "h-2": "User/Admin",
    "0-0": "New user welcome",
    "0-1": "email",
    "0-2": "user",
    "1-0": "Password reset",
    "1-1": "email",
    "1-2": "user",
    "0-3": "Option on user creation/import",
    "1-3": "Clicking on the forgotten password link",
    "h-3": "Triggered By",
    "2-0": "Checkin/Checkout",
    "2-1": "email, slack",
    "2-2": "user, admin",
    "2-3": "Set at the item category level",
    "3-0": "Require acceptance",
    "3-1": "email",
    "3-2": "user",
    "3-3": "Admin Settings > General",
    "4-0": "Expected checkin",
    "4-1": "email",
    "4-2": "user, admin",
    "4-3": "`php artisan snipeit:expected-checkin`",
    "5-0": "Item expiration",
    "5-1": "email",
    "5-2": "admin",
    "5-3": "`php artisan snipeit:expiring-alerts`",
    "6-0": "Low inventory alerts",
    "6-1": "email",
    "6-2": "admin",
    "6-3": "`php artisan snipeit:inventory-alerts`",
    "7-0": "Audit",
    "7-1": "slack",
    "7-2": "admin",
    "7-3": "Auditing an asset",
    "9-0": "Asset requested",
    "9-1": "email, slack",
    "9-2": "admin",
    "9-3": "User requests an asset or asset model",
    "10-0": "Asset request canceled",
    "10-1": "email, slack",
    "10-2": "admin",
    "10-3": "User cancels a request for an asset or asset model",
    "11-0": "Slack test",
    "11-1": "slack",
    "11-2": "admin",
    "11-3": "Click on the Test Slack button in Settings",
    "12-0": "Test email",
    "12-1": "email",
    "12-2": "admin",
    "12-3": "Click on the Test Email button in Settings",
    "8-0": "Audit Due / Overdue",
    "8-1": "email",
    "8-2": "admin",
    "8-3": "`php artisan snipeit:upcoming-audits`"
  },
  "cols": 4,
  "rows": 13
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "Please note that the New User Welcome email cannot be resent after the user is created, as passwords are stored in a one-way hash. Since we cannot decrypt them, we cannot send a user their password after they've been created. The user can use the Forgotten Password link to reset their password instead.",
  "title": "New User Welcome Email"
}
[/block]