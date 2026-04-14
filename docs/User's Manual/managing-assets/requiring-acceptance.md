---
title: Asset Acceptance
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
If the asset model that an asset belongs to is part of a category that requires asset acceptance, an email will be dispatched to the user, prompting them to login and click on a link to confirm that they have received the device.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/6b5efdc-Asset_Categories____Snipe-IT_Demo.png",
        "Asset_Categories____Snipe-IT_Demo.png",
        1169,
        559,
        "#356989"
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Physical Signatures"
}
[/block]
Starting from version 3.6.0, you can require a physical signature on asset with the asset acceptance/declination.  With this enabled, users will be prompted with an on-screen signature box where they can sign their name with their mouse, or their finger on any touch-enabled device.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/a2e246e-require-signature.gif",
        "require-signature.gif",
        800,
        442,
        "#ebebf1"
      ]
    }
  ]
}
[/block]
To enable this, simply turn it on in your Admin > Settings.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/817bbb3-Screen_Shot_2016-11-02_at_3.53.36_AM.png",
        "Screen Shot 2016-11-02 at 3.53.36 AM.png",
        1486,
        126,
        "#8f8f8f"
      ]
    }
  ]
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "Important",
  "body": "Remember that you must enable the acceptance requirement at the category level for your users to actually receive the email requiring them to accept an asset. This provides more granular acceptance options for a wider range of asset type."
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/a4173f9-Update_Category____Snipe-IT_Demo.png",
        "Update_Category____Snipe-IT_Demo.png",
        1171,
        721,
        "#346380"
      ]
    }
  ]
}
[/block]