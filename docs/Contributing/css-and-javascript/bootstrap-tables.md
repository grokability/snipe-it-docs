---
title: Bootstrap Tables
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
In version 4.1.11-pre, we've been transitioning to using [Bootstrap Table's](http://bootstrap-table.wenzhixin.net.cn/documentation/) **data attributes** more, to give us a little more flexibility with how our tables work. While they'll be the same *most* of them, there are definitely times we want to suppress the export or refresh screen, etc.

In your blade, this is how you would call the most detailed specification for a table. (This example is from the asset listing page.)
[block:code]
{
  "codes": [
    {
      "code": "<table\n    data-advanced-search=\"true\"\n    data-click-to-select=\"true\"\n    data-columns=\"{{ \\App\\Presenters\\AssetPresenter::dataTableLayout() }}\"\n    data-cookie-id-table=\"assetsListingTable\"\n    data-pagination=\"true\"\n    data-id-table=\"assetsListingTable\"\n    data-search=\"true\"\n    data-show-columns=\"true\"\n    data-show-export=\"true\"\n    data-show-footer=\"true\"\n    data-show-refresh=\"true\"\n    data-sort-order=\"asc\"\n    data-sort-name=\"name\"\n    data-toolbar=\"#toolbar\"\n    id=\"assetsListingTable\"\n    class=\"table table-striped snipe-table\"\n    data-url=\"{{ route('api.assets.index',\n        array('status' => e(Input::get('status')),\n        'order_number'=>e(Input::get('order_number')),\n        'company_id'=>e(Input::get('company_id')),\n        'status_id'=>e(Input::get('status_id')))) }}\"\n    data-export-options='{\n    \"fileName\": \"export{{ (Input::has('status')) ? '-'.str_slug(Input::get('status')) : '' }}-assets\",\n    \"ignoreColumn\": [\"actions\",\"image\",\"change\",\"checkbox\",\"checkincheckout\",\"icon\"]\n    }'>\n  </table>",
      "language": "php"
    }
  ]
}
[/block]
The order these attributes appear in do not matter, but we typically try to keep them alphabetical so we can clearly see which attributes are being set.
[block:parameters]
{
  "data": {
    "0-0": "`data-advanced-search`",
    "h-0": "Attribute",
    "h-1": "Default",
    "h-2": "Notes",
    "0-1": "`false`",
    "0-2": "This creates the advanced search (the one that pops up a modal form with searchable fields). This cannot be used without a backend that is expecting to handle filter parameters, and **must** have the `data-id-table` attribute set. This particular feature is very poorly documented in the Bootstrap Tables extensions documentation. :(",
    "1-0": "`data-click-to-select`",
    "1-1": "`false`",
    "1-2": "Setting this attribute to `true` will allow you to click anywhere in the row to select the row checkbox(es).",
    "2-0": "`data-columns`",
    "2-2": "If you choose to set this, you should pass it a JSON object with the column attributes. These are commonly found in the model's  `Presenter::dataTableLayout()` method, but not always. (We don't always bother for very simple data displays.",
    "3-0": "`data-cookie-id-table`",
    "3-2": "The CSS id selector we should use for the table's cookie.",
    "4-0": "`data-pagination`",
    "4-1": "`false",
    "4-2": "You must set this explicitly if you wish to use page numbers in your table. (There are only a few instances, like the dashboard recent activity, where we wouldn't want to enable pagination.)",
    "5-0": "`data-id-table`",
    "5-2": "Required for the Advanced Search to show up in the toolbar.",
    "6-0": "`data-search`",
    "6-1": "`false`",
    "6-2": "Set this to `true` to enable searching the table. Note that server-side tables will need to have the backend in place to search on the fields you're trying to search on.",
    "7-0": "`data-show-columns`",
    "7-1": "`false`",
    "7-2": "Set this to true to show the column selector that allows people to show/hide columns.",
    "8-0": "`data-show-export`",
    "8-1": "`false`",
    "8-2": "Set this to true to show the  export option.",
    "9-0": "`data-show-footer`",
    "9-1": "`false`",
    "9-2": "Set this to true to show a sum at the bottom of the table. \n\nAdditionally, you'll need to specify `data-footer-formatter=\"sumFormatter\"` on whichever columns you wish to have tallied.",
    "10-0": "`data-show-refresh`",
    "10-1": "`false`",
    "10-2": "Set this to true to show the refresh button on the table.",
    "11-0": "`data-sort-order`",
    "11-1": "`asc`",
    "11-2": "What order (asc vs desc) to pass the table's AJAX call on page load (before the user has selected anything for sorting). I don't know why this defaults to asc in bootstrap tables, but it does.",
    "12-0": "`data-sort-name`",
    "12-1": "",
    "12-2": "The fieldname you want to sort on by default.",
    "13-0": "`data-toolbar`",
    "13-2": "The CSS class for the custom toolbar (if any) that we want to include.",
    "14-0": "`id`",
    "14-1": "",
    "14-2": "Another badly documented attribute here. If you want to use the sticky headers on the tables, be sure to set this.",
    "15-0": "`class`",
    "15-1": "",
    "15-2": "This should usually be set to `table table-striped snipe-table`",
    "16-0": "`data-url`",
    "16-2": "The `{{ route() }}` to the API call w need to populate the table.",
    "17-0": "`data-export-options`",
    "17-2": "This is super gross the way this is implemented, but at least we have data attributes now, so I won't complain. \n\nThis should look something like this:\n\n`data-export-options='{\n                \"fileName\": \"export{{ (Input::has('status')) ? '-'.str_slug(Input::get('status')) : '' }}-assets\",\n                \"ignoreColumn\": [\"actions\",\"image\",\"change\",\"checkbox\",\"checkincheckout\",\"icon\"]\n                }'`\n\nThe ignored columns are those that should not be included in the export, even if the user has them visible when they select the export option."
  },
  "cols": 3,
  "rows": 18
}
[/block]