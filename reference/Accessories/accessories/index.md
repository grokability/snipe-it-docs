---
title: /accessories
excerpt: Return a listing of accessories
api:
  file: snipe-it-rest-api.json
  operationId: accessories
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
(The HTML will be stripped from the actual response in the finished API)
[block:api-header]
{
  "type": "basic",
  "title": "Sortable Columns"
}
[/block]

[block:parameters]
{
  "data": {
    "0-0": "`id`",
    "h-0": "Field Name",
    "h-1": "Description",
    "0-1": "Asset ids",
    "1-0": "`name`",
    "1-1": "Asset names",
    "2-0": "`asset_tag`",
    "2-1": "Asset unique asset tag",
    "3-0": "`serial`",
    "3-1": "Asset serial numbers",
    "4-0": "`model`",
    "4-1": "Name of the associated asset model",
    "5-0": "`model_number`",
    "5-1": "Model number of the associated asset model",
    "6-0": "`last_checkout`",
    "6-1": "Date the asset was last checked out",
    "7-0": "`category`",
    "7-1": "Name of the asset model's associated category",
    "8-0": "`manufacturer`",
    "8-1": "Name of the asset's manufacturer",
    "9-0": "`notes`",
    "9-1": "Asset notes",
    "10-0": "`expected_checkin`",
    "10-1": "Expected checkin date",
    "11-0": "`order_number`",
    "11-1": "Order number associated with the asset",
    "12-0": "`companyName`",
    "12-1": "Company name associated with the asset, if applicable",
    "13-0": "`location`",
    "13-1": "Name of the location of the asset, either the default Ready to Deploy location, or the assigned user's location",
    "14-0": "`image`",
    "14-1": "Name of the optional image file associated with the asset",
    "15-0": "`status_label`",
    "15-1": "Name of the status label associated with the asset",
    "16-0": "`assigned_to`",
    "16-1": "Name of the person the asset is assigned to",
    "17-0": "`created_at`",
    "17-1": "Date the asset was created",
    "18-0": "`purchase_date`",
    "18-1": "Date the asset was purchased",
    "19-0": "`purchase_cost`",
    "19-1": "Purchase cost of the asset"
  },
  "cols": 2,
  "rows": 20
}
[/block]