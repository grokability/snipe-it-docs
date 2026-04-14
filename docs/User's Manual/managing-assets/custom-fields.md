---
title: Custom Fields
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
Custom fields and fieldsets are available in Snipe-IT versions `2.1.0-pre` and later.

Custom fields allow you to track additional information about your assets that the default asset attributes don't cover.

Think of custom fieldsets as collections of custom fields. You can have a custom fieldset with just one custom field in it, or multiple custom fields. The idea of fieldsets is to keep commonly used fields grouped together so you don't have to add fields one-by-one to asset models.

Custom fieldsets are assigned at the asset model level. So, for example, if you track mobile phones as Assets, you could create custom fields for "IMEI", "SIM", "Phone Number", etc.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/32o7huQSZWYKUIQFfgdV_sim.png",
        "sim.png",
        "1344",
        "650",
        "#58ab66",
        ""
      ],
      "caption": "New custom field"
    }
  ]
}
[/block]
You would then add all of those mobile phone related fields to a new "Mobile Phones" custom fieldset, and assign it to one of your mobile phone asset models.


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/l5XhzgB5TEmX6jL8kEGk_mobile-phones.png",
        "mobile-phones.png",
        "1368",
        "390",
        "#5aba5a",
        ""
      ],
      "caption": "Mobile phones fieldset"
    }
  ]
}
[/block]
When you're adding a field to a fieldset, you can select whether that field should be required, what order it should appear in, and then select the fieldset to add from the select box.


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/KIFpR0QZTYiQYDYLdtFf_add-to-fieldset.png",
        "add-to-fieldset.png",
        "1628",
        "874",
        "#869bb0",
        ""
      ]
    }
  ]
}
[/block]
Then, for any mobile phone assets you create that belong to that asset model, the custom fields attributes will automatically appear.

To break it down step by step:

- Create the new custom fields you want in your custom fieldset.
- Create the new custom fieldset, and add the custom fields you just created.
- Go to Admin > Asset Models and edit an asset model, selecting the custom fieldset you just created.

You can create the fields first, or the fieldset first, but be sure to add the new fields to your fieldset, and then associate that fieldset to an asset model to see those new fields on your asset forms.

Once your asset models have custom fieldsets associated with them, your new values will appear on the asset view and edit pages, and in the main asset listing table. You will be able to search/sort on these fields (as well as show/hide them in the table view) the same as you can the other built-in fields.


[block:api-header]
{
  "type": "basic",
  "title": "Custom Field Validation"
}
[/block]
We have provided support for basic input validation on the custom fields you create. When creating the fields, you'll have the option of selecting the `Format` the text input for your new fields should be in when your admins add or edit assets. You have several pre-defined options:


[block:parameters]
{
  "data": {
    "h-0": "Format",
    "h-1": "Description",
    "0-0": "`ANY`",
    "0-1": "No input validation. Any text is acceptable.",
    "1-0": "`ALPHA`",
    "1-1": "The field under validation must be entirely alphabetic characters.",
    "2-0": "`ALPHA-DASH`",
    "3-0": "`NUMERIC`",
    "2-1": "The field under validation may have alpha-numeric characters, as well as dashes and underscores.",
    "4-0": "`ALPHA-NUMERIC`",
    "4-1": "The field under validation must be entirely alpha-numeric characters.",
    "5-0": "`EMAIL`",
    "5-1": "The field under validation must be formatted as an e-mail address.",
    "3-1": "The field under validation must be numeric.",
    "6-0": "`DATE`",
    "6-1": "The field under validation must be a valid date according to the `strtotime` PHP function.",
    "7-0": "`URL`",
    "7-1": "The field under validation must be a valid URL.",
    "8-0": "`IP`",
    "8-1": "The field under validation must be an IP address.",
    "9-0": "`IPV4`",
    "9-1": "The field under validation must be an IPv4 address.",
    "10-0": "`IPV6`",
    "10-1": "The field under validation must be an IPv6 address.",
    "11-0": "`MAC`",
    "11-1": "The field under validation must be a valid MAC address.",
    "12-0": "`BOOLEAN`",
    "12-1": "The field under validation must be able to be cast as a boolean. Accepted input are true, false, 1, 0, \"1\", and \"0\".",
    "13-0": "`CUSTOM`",
    "13-1": "This field allows you to use a regex expression for validation. It should start with `regex:` - for example, to validate that a custom field value contains a valid IMEI (15 numeric digits), you would use `regex:/^[0-9]{15}$/`."
  },
  "cols": 2,
  "rows": 14
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "Note:",
  "body": "To import custom fields, please see the [Importing](doc:importing-assets)  notes."
}
[/block]

[block:api-header]
{
  "title": "Common Custom Fields Regexes"
}
[/block]
Multiple Mac addresses: `regex:/^([0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2}|([0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2}(,([0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2})*/`