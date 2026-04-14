---
title: Changes to the Data Tables
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
While it's pretty straightforward, getting a new field to appear in a data table (the list of results that gets Ajaxed in on one of the list pages) take a little more work than you might expect. This is because we need to update multiple different files in order to ensure the data is displayed correctly.


[block:api-header]
{
  "title": "The API Controller"
}
[/block]
This is the first place to start when adding something to the data tables. Incidentally, since the data tables consume the API, you'll also be adding this to the API itself.

In the initial query for the  method you're looking at, you may see an array called `$allowed_columns`. This array is used to tell the controller what table-specific fields can be  searched/sorted on. The reason we have to do that is because many of the columns that appear in the data tables do not exist on the main table you're looking at, but instead exist through relational tables elsewhere. If you try to click on the table header to sort by a relationship on  another table, you'll get an error since that column doesn't exist on the base table.

In this example, we're stating what columns on the `assets` table can be safely sorted by, since those are fields that actually exist on the `assets` table. 
[block:code]
{
  "codes": [
    {
      "code": "$allowed_columns = [\n            'id',\n            'name',\n            'asset_tag',\n            'serial',\n            'model_number',\n            'last_checkout',\n            'notes',\n            'expected_checkin',\n            'order_number',\n            'image',\n            'assigned_to',\n            'created_at',\n            'updated_at',\n            'purchase_date',\n            'purchase_cost',\n            'last_audit_date',\n            'next_audit_date',\n            'warranty_months',\n            'checkout_counter',\n            'checkin_counter',\n            'requests_counter',\n        ];",
      "language": "php"
    }
  ]
}
[/block]