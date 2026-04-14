---
title: Slack Integration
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
      slug: asset-tags
      title: Asset Tags
---
Snipe-IT allows integration with Slack, which will allow you to get notifications to a specified Slack channel when someone checks an asset, license, component or consumable in or out. 

To configure your Snipe-IT installation with Slack integration, go to `Admin > Settings`, and click on the `Slack Settings` section. 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/a2c8ca5-Screen_Shot_2016-08-30_at_12.16.50_PM.png",
        "Screen Shot 2016-08-30 at 12.16.50 PM.png",
        1972,
        460,
        "#4a7691"
      ],
      "caption": "Slack integration in Admin > Settings"
    }
  ]
}
[/block]
You'll need to [create an incoming Slack webhook integration](https://my.slack.com/services/new/incoming-webhook) in your Integrations page on the Slack website, and then grab the endpoint that Slack provides you. Paste that URL into the Slack Endpoint field, and then select a valid Slack channel (this should start with `#`, like `#IT-ops`).