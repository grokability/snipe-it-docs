---
title: Notifications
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
      slug: slack-integration
      title: Slack Integration
    - type: basic
      slug: email-alerts
      title: Email Alerts
---
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/13d4d10-Screen_Shot_2017-11-15_at_9.25.01_PM.png",
        "Screen Shot 2017-11-15 at 9.25.01 PM.png",
        2522,
        1984,
        "#305e77"
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Email Alerts Enabled"
}
[/block]
If selected, this will will send email alerts to the **Send Alerts To** address (below), if there are any alerts triggered. Alerts include low inventory, license expiration, and warranty expiration notifications. 
[block:api-header]
{
  "title": "Show Alerts in Top Menu"
}
[/block]
You can enable or disable inventory alerts in the top navigation bar by enabling or disabling this option. 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/e1797ab-alerts.gif",
        "alerts.gif",
        1132,
        724,
        "#efedf1"
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Send Alerts To"
}
[/block]
This should be an email address or comma-separated array of email addresses that alerts should be sent to. 

We recommend that you use an IT distribution list so that recipients can be managed through your organization's directory services. This allows to you make sure that recipient list is up to date at the source, versus having to update this list in Snipe-IT any time a staffing change occurs. 
[block:api-header]
{
  "title": "Expiring Alerts Threshold (in days)"
}
[/block]
For warranty or license expirations, this value allows you specify the threshold at which Snipe-It should start notifying you. For example, if you set a value of 60 days here, you would begin to get alerts about expiring assets or warranties starting 60 days before they expire.
[block:api-header]
{
  "title": "Inventory Alert Threshold"
}
[/block]
This value gives you a little padding with your minimum quantities. If you have a minimum quantity of 10 on an accessory but you want to be alerted before it actually hits that minimum quantity, set an additional threshold here.
[block:api-header]
{
  "title": "Audit Interval"
}
[/block]
If you're using the audit feature, this setting is used to pre-populate the next audit date once an audit has been performed. 
[block:api-header]
{
  "title": "Audit Warning Threshold"
}
[/block]
This setting specifies how many days in advance we should warn you when assets are due for auditing.