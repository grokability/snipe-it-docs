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

[block:api-header]
{
  "title": "Viewing Signatures"
}
[/block]
To review acceptance signatures, simply go to the asset's History tab. (You may need to show the column using the column selector.)


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/ed65438-Screen_Shot_2018-03-07_at_2.02.02_PM.png",
        "Screen Shot 2018-03-07 at 2.02.02 PM.png",
        388,
        363,
        "#f8f9fa"
      ]
    }
  ]
}
[/block]
Once visible, the asset history tab will show the signatures of all users who have signed for acceptance of an asset. 


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/e7f5c31-Screen_Shot_2018-03-07_at_2.08.10_PM.png",
        "Screen Shot 2018-03-07 at 2.08.10 PM.png",
        1342,
        468,
        "#f8f9fa"
      ]
    }
  ]
}
[/block]
Clicking on the signature will display a larger version.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/af03209-Screen_Shot_2018-03-07_at_2.02.27_PM.png",
        "Screen Shot 2018-03-07 at 2.02.27 PM.png",
        1343,
        520,
        "#9c9d9d"
      ]
    }
  ]
}
[/block]
Signatures files are stored in `storage/private_uploads/signatures`.