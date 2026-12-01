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
      slug: webhook-integration
      title: Webhook Integration
    - type: basic
      slug: email-alerts
      title: Email Alerts
---
<Image align="center" src="https://files.readme.io/bd38eee44aaf13a7302e2f741ca7fbab55121cd38c73177c62b12f936e74040b-frame_generic_light-11.png" />

## Email Alerts Enabled

If selected, this will will send email alerts to the **Send Alerts To** address (below), if there are any alerts triggered. Alerts include low inventory, license expiration, and warranty expiration notifications.

## Show Alerts in Top Menu

You can enable or disable inventory alerts in the top navigation bar by enabling or disabling this option.

![1132](https://files.readme.io/e1797ab-alerts.gif "alerts.gif")

## Send Alerts To

This should be an email address or comma-separated array of email addresses that alerts should be sent to.

We recommend that you use an IT distribution list so that recipients can be managed through your organization's directory services. This allows to you make sure that recipient list is up to date at the source, versus having to update this list in Snipe-IT any time a staffing change occurs.

## CC Email

Enter one or more comma-separated email addresses. Choose **Always send copy upon checkin/checkout** or **Only send copy upon checkout if acceptance is required**.

## Expiring Alerts Threshold (in days)

For warranty or license expirations, this value allows you specify the threshold at which Snipe-It should start notifying you. For example, if you set a value of 60 days here, you would begin to get alerts about expiring assets or warranties starting 60 days before they expire.

## Inventory Alert Threshold

This value gives you a little padding with your minimum quantities. If you have a minimum quantity of 10 on an accessory but you want to be alerted before it actually hits that minimum quantity, set an additional threshold here.

## Due For Checkin Warning

Choose how many days before an asset's expected check-in date it appears in the **Due for Checkin** list.

## Audit Interval

The audit interval sets the number of months used to calculate the next audit date. When you change the interval, select the option to update existing next audit dates if you want to shift scheduled dates by the difference between the old and new intervals.

## Audit Warning Threshold

This setting specifies how many days in advance we should warn you when assets are due for auditing.
