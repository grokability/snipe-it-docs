---
title: Importing History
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
Version 3.3 of Snipe-IT provides for a basic history importer. If you were previously tracking checkouts by way of Google Docs or an Excel spreadsheet and you'd like to import older history (not just current status), this tool allows you to do so.

You can find the history importer in your left-side menu, under the `Assets` section.
[block:callout]
{
  "type": "warning",
  "body": "The assets and users MUST already exist in the system, or they will be skipped.",
  "title": "IMPORTANT:"
}
[/block]
**Matching assets for history import happens against the asset tag.** 

The Snipe-IT History Importer will try to find a matching user based on the user's name you provide, and the criteria you select from the history import form. If you do not select any criteria in the form, it will simply try to match on the username format you configured in the `Admin < Settings`.

Fields included in the CSV must match the headers: **Date, Asset Tag, Name**:

[block:parameters]
{
  "data": {
    "h-0": "Column Header",
    "h-1": "Examples",
    "h-2": "Notes",
    "0-0": "Date",
    "1-0": "Asset Tag",
    "1-2": "This is the asset tag of the existing asset you'd like to import that checkout for.",
    "2-0": "Name",
    "2-1": "`Jane Smith`",
    "2-2": "The name (firstname lastname) of the user the asset was checked out to.",
    "1-1": "`SN23455`",
    "0-1": "`2015-10-08`\n`2015/10/08`\n`10/08/2016`\n`10/8/2016`\n`10/08/2016`",
    "0-2": "Checkout date. Can take any date format that can be translated by `strtotime()`, but YYYY-mm-dd will always be easiest. Do not use dd-mm-YYYY, as it will not parse correctly."
  },
  "cols": 3,
  "rows": 3
}
[/block]

[block:callout]
{
  "type": "danger",
  "title": "IMPORTANT:",
  "body": "- Any additional fields will be ignored\n- History should be ordered by date in ascending order."
}
[/block]