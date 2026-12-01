---
title: Webhook Integration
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
Snipe-IT allows integration with Slack, Google Workspaces, Microsoft Teams, or other arbitrary compatible webhooks, which will allow you to get notifications to a specified channel when someone checks an asset, license, component or consumable in or out.

<Image align="center" src="https://files.readme.io/bd41a63bd607779e9fbcca368459a4ab35bf6304c7129accdc4a7fd6d0a53e8b-frame_generic_light-12.png" />

## Where to configure webhooks

Open **Admin > Integrations** to configure the default webhook. The **Companies with Webhooks** list shows which companies use their own settings.

## Company-specific webhooks

Edit a company to set its own check-in and check-out webhook. Snipe-IT uses the company assigned to the inventory item, or the company assigned to the license for a license seat. If that company has a webhook endpoint, notifications go there. Otherwise, Snipe-IT uses the global webhook settings.

# Creating an Incoming Workflow in Slack

To configure your Snipe-IT installation with Slack integration, go to `Admin > Settings`, and click on the `Integrations` section.

![](https://files.readme.io/bbf29b6-Screen_Shot_2018-06-21_at_7.47.19_AM.png "Screen Shot 2018-06-21 at 7.47.19 AM.png")

If you're using Slack, you'll need to [create an incoming Slack webhook integration](https://my.slack.com/services/new/incoming-webhook) in your Integrations page on the Slack website, and then grab the endpoint that Slack provides you. Paste that URL into the Slack Endpoint field, and then select a valid Slack channel (this should start with `#`, like `#IT-ops`).

You can use the "Test Integration" button ONLY after you've saved your initial Slack settings.

# Creating an Incoming Workflow in Microsoft Teams

* Select the channel in Microsoft teams where you want the notifications to be posted.
  Click on the More Options (**...**) and select Workflows.

<Image align="center" src="https://files.readme.io/d2f24349c8776505a6364ac79f635fdaad26bec06ceda1e5990816d197e0fe0d-workflow.jpg" />

* Choose **Post to a channel when a webhook request is received** then name your workflow or leave it as is and press next.
* Select the Team and the Channel that you want this workflow to be associated with.
* Copy the workflow URL provided into the **Microsoft Teams Endpoint** in Snipe-IT.

<Image align="center" src="https://files.readme.io/56940fe77f2d5c8f955b34b32d60f2ed7324e4115d270d8423fe7b4d030a2e16-workflow_url.jpg" />

<br />

* Get a successful response from clicking the **Test Microsoft integration** and you will be able to save your webhook and begin receiving notifications.

<Image align="center" src="https://files.readme.io/704443989f499ad0a35466dff4b057376a30b3cf7ed289715d6cdb3d62fedca6-webhook_success.jpg" />

<br />

# Creating a Google Workspaces Webhook

* Select a **Space** or create a Space that you would like to receive the notifications. For this example, I’m selecting **Webhooks**.

<Image align="center" src="https://files.readme.io/df38d7414b1f80561b2364b4592f6615bbc81fb22ac9a750d5a38155cd009f27-Screenshot_2024-11-20_at_9.07.11_AM.png" />

* Open the dropdown menu next to the Space name and select **Apps & Integrations**.

<Image align="center" src="https://files.readme.io/3b1fc9438fda199a11de2cf5d880187f825e1d78a9106e42f021b69cc6ad0cd8-Screenshot_2024-11-20_at_9.08.00_AM.png" />

* Click on **+Add webhook**, name your webhook and optionally apply an avatar.
* Copy the workflow URL provided into the **Google Workspaces Endpoint** in Snipe-IT.

<br />

<Image align="center" src="https://files.readme.io/f3347d8668f50eb8576e1e6b29ba3fe01779a9916bcac114eb1fc0289da08844-Screenshot_2024-11-20_at_9.08.38_AM.png" />

* Get a successful response from clicking the **Test Google integration** and you will be able to save your webhook and begin receiving notifications.

<Image align="center" src="https://files.readme.io/0875fe860399a1917f8295f8bc2521c87fd5294f4f21712d3bda0686ea71b4cb-Screenshot_2024-11-20_at_9.19.22_AM.png" />
