---
title: Importing Assets and More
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
      slug: importer-issues
      title: Importer Issues
---
There is a Web GUI importer available in the **Import** section that will allow you to upload and process and import a **comma-delimited **CSV through the web interface. The importer may choke on larger imports, so if you have more than several hundred records to import, you may wish to use the command-line tool.

Make sure you have your organization's domain name, email format and username format set in **Admin > Settings**, so that it knows what domain to use when generating email addresses and usernames if none are provided in your CSV.

[Hosted customers](https://snipeitapp.com/hosting) can send their CSVs to [support@snipeitapp.com](mailto:support@snipeitapp.com) if you're having trouble with the Web GUI and we'll take care of it for you. **Please note that self-hosted customers should go through [normal free support channels](https://snipeitapp.com/support).** 
[block:callout]
{
  "type": "danger",
  "body": "__BACK UP YOUR DATABASE FIRST__. Always run a backup (Admin > Backups) before running the importer, so that you have a clean place to roll back to if something goes wrong.",
  "title": "IMPORTANT"
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Usage"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:import path/to/your/file.csv ",
      "language": "shell"
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Optional Arguments"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Option",
    "h-1": "Values",
    "h-2": "Notes",
    "h-3": "Required",
    "0-0": "`--item-type`",
    "0-1": "`Asset`, `Accessory`, `Consumable`",
    "0-2": "Defaults to Asset",
    "0-3": "No",
    "1-0": "`--logfile`",
    "1-1": "Any valid path",
    "1-2": "Defaults to `snipe-it-directory/storage/logs/importer.log`",
    "1-3": "No",
    "2-0": "`--verbose`",
    "2-1": "None",
    "2-2": "Prints all information going to the log to screen as it processes.",
    "2-3": "No",
    "3-0": "`--user_id`",
    "3-1": "Integer representing user ID",
    "3-2": "The user id to import assets as.  Defaults to 1.",
    "3-3": "No",
    "4-0": "`--update`",
    "4-1": "None",
    "4-2": "If flag is passed, the importer will attempt to update items instead of ignoring duplicates",
    "4-3": "No."
  },
  "cols": 4,
  "rows": 5
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "CSV Format"
}
[/block]
The importer reads the first row of the CSV file to determine what each column is.  
[block:callout]
{
  "type": "danger",
  "body": "The value in the header cell MUST MATCH one of the following options, or one of your existing Custom Field names. Please make sure there are no leading or trailing spaces in the header column names, and no blank lines at the end of your CSV. Header field names are not case-sensitive.\n\n**The CSV importer can currently only support automatically checking assets out to people, not to locations, other assets, etc. You should use the bulk checkout functionality for importing assets that are checked out to non-people.**",
  "title": "IMPORTANT"
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Sample CSV Downloads"
}
[/block]
- [Sample asset import CSV](https://snipeitapp.com/assets/downloads/sample-assets.csv)
- [Sample accessories import CSV](https://snipeitapp.com/assets/downloads/sample-accessories.csv)
- [Sample consumables import CSV](https://snipeitapp.com/assets/downloads/sample-consumables.csv)
- [Sample users import CSV](https://snipeitapp.com/assets/downloads/sample-users.csv)
- [Sample licenses import CSV](https://snipeitapp.com/assets/downloads/sample-licenses.csv)
- [Sample components import CSV](https://snipeitapp.com/assets/downloads/sample-components.csv)
[block:api-header]
{
  "type": "basic",
  "title": "Common Fields"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Field",
    "h-1": "Example Data",
    "h-2": "Required",
    "h-3": "Notes",
    "0-0": "Item Name",
    "1-0": "Company",
    "2-0": "Category",
    "3-0": "Location",
    "4-0": "Purchase Date",
    "5-0": "Purchase Cost",
    "0-1": "`Karen 2015`",
    "0-2": "No",
    "1-1": "`MacandDonalds`",
    "1-2": "No",
    "1-3": "Created if it doesn't exist. Leave this blank if you don't need to support multiple companies.",
    "2-3": "Created if it doesn't exist",
    "3-3": "Created if it doesn't exist",
    "2-1": "`Laptop`",
    "3-1": "`San Diego`",
    "3-2": "No",
    "2-2": "Yes",
    "4-1": "`2015-01-12`",
    "4-2": "No",
    "4-3": "Can take any date format that can be translated by `strtotime()`",
    "5-2": "No",
    "5-1": "`2999.99` (without commas or currency symbols)",
    "5-3": "Cost of asset"
  },
  "cols": 4,
  "rows": 6
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Asset-Only Fields"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Field",
    "h-1": "Example Data",
    "h-2": "Required",
    "0-0": "Full Name",
    "1-0": "Email",
    "2-0": "Username",
    "3-0": "Model Name",
    "4-0": "Manufacturer",
    "5-0": "Model Number",
    "6-0": "Serial",
    "7-0": "Asset Tag",
    "8-0": "Notes",
    "9-0": "Image",
    "10-0": "Status",
    "11-0": "Warranty months",
    "0-1": "`Firstname Lastname`",
    "h-3": "Notes",
    "0-2": "No",
    "0-3": "No commas. First name first, last name last",
    "1-1": "`you@example.com`",
    "1-2": "No",
    "1-3": "If empty, will be generated using the `email_format` and `domain` you provide in Admin > Settings",
    "2-1": "`yourname.lastname`",
    "2-2": "No",
    "2-3": "If empty, will be generated using the `username_format` you provide in Admin > Settings",
    "3-1": "`MBP Retina 13-inch`",
    "3-2": "Yes",
    "3-3": "Created if it doesn't exist",
    "4-1": "`Apple`",
    "4-2": "Yes",
    "4-3": "Created if it doesn't exist",
    "5-1": "`MacbookPro12,1`",
    "5-2": "No",
    "6-1": "`C20095805496869045H6`",
    "6-2": "No",
    "7-1": "`KJH90890`",
    "7-2": "Yes",
    "8-1": "`Karens old machine`",
    "8-2": "No",
    "9-1": "`Filename.jpg`",
    "9-2": "No",
    "9-3": "If Present, this is the basename of the image assocaited with the item.  **Images must be manually uploaded to public/uploads/assets**.",
    "10-1": "`Ready to Deploy`",
    "10-2": "No",
    "10-3": "A status label applied to the item.  Created if it doesn't exist. If you leave this blank and provide a username, it will automatically be checked out to that user. If you leave this blank without a user, it will automatically be set to Ready to Deploy.",
    "11-1": "`15`",
    "11-2": "No",
    "11-3": "Time in months until warranty expires",
    "12-0": "Checkout Type",
    "12-1": "`user`",
    "12-2": "No",
    "12-3": "Should we checkout to a user or to a location?  Defaults to user, and user is implied if the field does not exist.",
    "13-0": "Checkout Location",
    "13-1": "`Planet Mars`",
    "13-2": "No",
    "13-3": "Name of Location to be checked out to if `checkout_type` is location.  This Location will be created if it does not exist.",
    "14-0": "Order Number",
    "14-1": "`PO-007`",
    "14-2": "No",
    "14-3": "The Purchase Order # for the asset. Will be shown next to Purchase Cost. This Purchase Order will be created if it does not exist.",
    "15-0": "Supplier",
    "15-1": "`Mike's Tech Shop`",
    "15-2": "No",
    "15-3": "Supplier name"
  },
  "cols": 4,
  "rows": 16
}
[/block]
Asset tag is no longer required if you have auto-incrementing enabled, however if you'd like to generate incrementing asset tags via Excel for some reason, you can do so easily [using this helpful guide](https://smallbusiness.chron.com/increment-number-excel-32931.html). 
[block:callout]
{
  "type": "warning",
  "title": "NOTE",
  "body": "If you enter a status, the system will generate the status label for you, but you will have to go in and edit the status to make sure it has the appropriate attributes. For example, if an asset is \"Archived Forever\", you'll need to go into Admin > Status Labels and edit the attributes of the \"Archived Forever\" status label to reflect that it is in an archived state."
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Accessory-ONLY/Consumable-ONLY Fields"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Field",
    "h-1": "Example Data",
    "h-2": "Required",
    "h-3": "Notes",
    "0-0": "Quantity",
    "0-1": "`15`",
    "0-2": "No",
    "0-3": "Amount of item in stock.  Defaults to 1."
  },
  "cols": 4,
  "rows": 1
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Importing Custom Fields"
}
[/block]
To import values for your custom fields, you MUST create the custom fields in Snipe-IT first. Once all of the custom fields you want to import to are created in Admin > Custom Fields, you can simply add additional columns to your CSV. Make sure the name of the Custom Field exactly matches your existing Custom Fields. Fields that cannot be matched will be skipped. 

**You'll still need to create Custom Fieldsets, assign your new Custom Fields to those field sets, and assign them to your newly imported models once you're done with your import. ** We don't currently try to create your fields on the fly, or try to assign them to Custom Fieldsets and Asset Models because bad data could make a real mess of things if we did. Future versions will have a nicer Web UI interface that will allow you to handle some of those tasks on the import.
[block:callout]
{
  "type": "warning",
  "title": "Custom Fields are stored as plain text",
  "body": "Custom fields formatted as 'dates' should be in the format: YYYY-MM-DD.\n\nCustom fields formatted as 'Checkbox' should be written as `value1, value2, value3` - with a comma, and a space in between each value."
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "What It Does"
}
[/block]
When you execute this command with a valid path to your CSV, the importer will:

- Split the user's name, creating `firstname` and `lastname`.
- If not user is provided, it assumes the asset is Ready to Deploy.
- If a user's name is provided, it assumes that asset is assigned to them
- If a user's name is provided but no email is provided, it will generate an email address using your domain and the pattern you specified in `email_format`
- Generate a password for the new user if a user's name is provided
- Create the user if they don't exist (based on their email address)
- Determine if the asset model exists based on Asset Model Name and Model Number combination
- Create the asset models, locations, category, etc if they don't currently exist, skip them if they do.
- If no user is provided, the asset gets created as ready to deploy instead of checked out to a user

[block:api-header]
{
  "type": "basic",
  "title": "Limitations & Notes"
}
[/block]
The importer isn't very smart. It currently does not do any validation other than checking to see if the record already exists in the database. It doesn't know that `Dell Inspiron` is the same asset as `Dell Insprion`. The quality of your data will make a big difference in the results you get, so if there's a lot of inconsistency, you're going to end up with with duplicates because the app has no way of knowing what you **meant** from what you wrote.
[block:api-header]
{
  "title": "Exporting Comma-Delimited CSVs on Windows"
}
[/block]
This is most common for Windows users in non-US regions, but if your Excel export is generating CSVs that are separated by something other than commas (semicolons, tabs, etc), you'll have to make a configuration change on your Windows system to get it to export correctly.

- Edit your Regional Settings or Windows (Regions and Language).
- On the Formats tab hit Additional Settings....
- Change the List Separator to the character you want to use as your CSV separator.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c9da6cd-JSzto.png",
        "JSzto.png",
        577,
        791,
        "#e9ebed"
      ]
    }
  ]
}
[/block]
Apply those changes, and now you can go back to Excel and save the file as a CSV. It should be saved using your chosen separator.