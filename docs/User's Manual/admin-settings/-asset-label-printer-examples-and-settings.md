---
title: '- Asset Label Printer Examples and settings'
excerpt: Some specific settings that some users have had success with
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
While Snipe-IT should work with any standard printer using sheet table stock and adjusting the label settings to whatever you need (based on label size), some users prefer to use label printers. 

While we haven't tested every available label printer, users have reported success with at least the following machines:

- Brother QL-800 and 2.4" tape
- Brother PT-E500 (24mm tape and scale can be used for 12mm)
- Brother PT-P700 (TZe-S241 3/4" (0.7) Extra Strength Adhesive Labels)

Using the 3/4" tape, to produce an asset label with Asset Tag and Serial, plus square logo and QR code use the settings here:

- Label Dimensions - 2.8 wide, 0.73 high
- Label Spacing 0.05 horizontal, 0 vertical
- Page Margins - 0.1 top, 0 bottom, 0.1 right, 0.2 left
- Page dimensions - 2.9 wide, 0.74 high
- Label visible fields - Serial and Asset Tag
- Dymo Labelwriter 400 with Large Address Labels (89mm x 36 mm)
- Zebra LP2824 Plus with 2.25 x 1.25 labels
[block:api-header]
{
  "title": "Brother PT-P950NW printer with 24mm (TZE251) laminated labels"
}
[/block]
Here are the settings for a Brother PT-P950NW printer with 24mm (TZE251) laminated labels.  Custom CSS is required to get everything to fit.  The printer spits out an extra 1" before the label for the feed, but if you switch to chain printing and just keep printing chains, there's no extra feed.   The final labels come out to 2.25".  There is about a 1/16" additional feed after the initial 2.25"
[block:code]
{
  "codes": [
    {
      "code": "div.qr_img {\n    width: 0.795in;\n    height: 0.795in;\n    float: left;\n    display: inline-block;\n    padding-right: .04in;\n    padding-top: .02in;\n  }\n    img.qr_img {\n    width: 100%;\n    height: 100%;\n    margin-top: 0%;\n    padding-left:5px;\n  }\n    img.barcode {\n    width: 100%;\n    display: block;\n    margin-left: auto;\n    float: left;\n    padding-top:5px;\n  }\n .qr_text {\n    width: 60%;\n    height: 0.42in;\n    padding-right: 3px;\n    padding-top: 5px;\n    font-family: arial, helvetica, sans-serif;\n    overflow: hidden !important;\n    display: inline-block;\n    white-space: nowrap;\n    text-align: left;\n  }\n  div.barcode_container {\n      float: left;\n      width: 60%;\n      display: inline;\n      height: 35px;\n      overflow: hidden !important;\n  }\ndiv.label-logo {\n    float: right;\n    display: inline-block;\n}\nimg.label-logo {\n    height: 0.43in;\n} \n",
      "language": "text",
      "name": "Custom CSS"
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/9c5e46e-brother-printer.PNG",
        "brother-printer.PNG",
        693,
        580,
        "#e0e3ea"
      ]
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/6b30338-label-settings.PNG",
        "label-settings.PNG",
        1229,
        594,
        "#fbfbfc"
      ]
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/b1345d9-chrome-printer.PNG",
        "chrome-printer.PNG",
        1328,
        877,
        "#d4d5d7"
      ]
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/b563596-20220525_074501.jpg",
        "20220525_074501.jpg",
        2784,
        1776,
        "#7f7c79"
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Avery L6011 labels on A4 sheets"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c04898e-Avery_L6011_A4.png",
        "Avery_L6011_A4.png",
        701,
        428,
        "#fbfbfb"
      ]
    }
  ]
}
[/block]