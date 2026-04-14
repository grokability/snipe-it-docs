---
title: Power BI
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
To pull data from the Snipe-IT API into Power BI, you will need to set up a new data source in Power BI. Go to `Get Data > Web` in [Power BI](http://app.powerbi.com/).

**Replace `yourslug.snipeitapp.com` in this example with whatever the URL of your Snipe-IT install is**.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/6856d87-image_1.png",
        "image (1).png",
        1079,
        589,
        "#f4f5f4"
      ],
      "caption": "Power BI > Get Data > Web"
    }
  ]
}
[/block]
Next you will set up your URL and HTTP parameters. You must use your API URL. You can find more information about our API endpoints within this documentation. 

For the *parameters* you will need to [generate an API key](/reference/generating-api-tokens) for the “Authorization” header which you will precede with “Bearer”. 

As is the same whenever you [authenticate with the Snipe-IT REST API](/reference/authenticating-with-the-api), you will need to set an `Accept` header and set that value to `application/json`, and also a `Content-Type` header, and set that value to `application/json`.

It should look something like this, if your API key were `MY-AWESOME-API-KEY`:
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Value",
    "0-0": "`Authorization`",
    "0-1": "`Bearer MY-AWESOME-API-KEY`",
    "1-0": "`Accept`",
    "1-1": "`application/json`",
    "2-0": "`Content-Type`",
    "2-1": "`application/json`"
  },
  "cols": 2,
  "rows": 3
}
[/block]

The Snipe-IT URL should include `/api/v1/` and then whatever Snipe-IT specific endpoints you're looking to interact with.  
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/ec62982-image_2.png",
        "image (2).png",
        703,
        486,
        "#f9f9f8"
      ]
    }
  ]
}
[/block]
Next be sure the connection type is set to Anonymous and then you are ready to connect.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/83ddcfd-image_3.png",
        "image (3).png",
        701,
        282,
        "#d2d2d1"
      ]
    }
  ]
}
[/block]
This should complete your data source setup. Repeat these steps for each API URL you wish to query.