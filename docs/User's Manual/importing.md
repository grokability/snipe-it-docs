---
title: Importing Assets and More
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
  pages:
    - type: basic
      slug: importer-issues
      title: Importer Issues
---
There is a Web GUI importer available in the **Import** section that will allow you to upload and process and import a **comma-delimited** CSV through the web interface. The importer may choke on larger imports, so if you have more than several hundred records to import, you may wish to use the command-line tool.

Make sure you have your organization's domain name, email format and username format set in **Admin > Settings**, so that it knows what domain to use when generating email addresses and usernames if none are provided in your CSV.

[Hosted customers](https://snipeitapp.com/hosting) can send their CSVs to [support@snipeitapp.com](mailto:support@snipeitapp.com) if you're having trouble with the Web GUI and we'll take care of it for you. **Please note that self-hosted customers should go through[normal free support channels](https://snipeitapp.com/support).** 

> ❗️ IMPORTANT
>
> **BACK UP YOUR DATABASE FIRST**. Always run a backup (Admin > Backups) before running the importer, so that you have a clean place to roll back to if something goes wrong.

## Usage

```shell
php artisan snipeit:import path/to/your/file.csv
```

## Optional Arguments

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Option
      </th>

      <th>
        Values
      </th>

      <th>
        Notes
      </th>

      <th>
        Required
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `--item-type`
      </td>

      <td>
        `Asset`, `Accessory`, `Consumable`
      </td>

      <td>
        Defaults to Asset
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `--logfile`
      </td>

      <td>
        Any valid path
      </td>

      <td>
        Defaults to `snipe-it-directory/storage/logs/importer.log`
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `--verbose`
      </td>

      <td>
        None
      </td>

      <td>
        Prints all information going to the log to screen as it processes.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `--user_id`
      </td>

      <td>
        Integer representing user ID
      </td>

      <td>
        The user id to import assets as.  Defaults to 1.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `--update`
      </td>

      <td>
        None
      </td>

      <td>
        If flag is passed, the importer will attempt to update items instead of ignoring duplicates
      </td>

      <td>
        No.
      </td>
    </tr>
  </tbody>
</Table>

## CSV Format

The importer reads the first row of the CSV file to determine what each column is.  

> ❗️ IMPORTANT
>
> The value in the header cell MUST MATCH one of the following options, or one of your existing Custom Field names. Please make sure there are no leading or trailing spaces in the header column names, and no blank lines at the end of your CSV. Header field names are not case-sensitive.
>
> **The CSV importer can currently only support automatically checking assets out to people, not to locations, other assets, etc. You should use the bulk checkout functionality for importing assets that are checked out to non-people.**

## Sample CSV Downloads

* [Sample asset import CSV](https://snipeitapp.com/assets/downloads/sample-assets.csv)
* [Sample accessories import CSV](https://snipeitapp.com/assets/downloads/sample-accessories.csv)
* [Sample consumables import CSV](https://snipeitapp.com/assets/downloads/sample-consumables.csv)
* [Sample users import CSV](https://snipeitapp.com/assets/downloads/sample-users.csv)
* [Sample licenses import CSV](https://snipeitapp.com/assets/downloads/sample-licenses.csv)
* [Sample components import CSV](https://snipeitapp.com/assets/downloads/sample-components.csv)

## Common Fields

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Field
      </th>

      <th>
        Example Data
      </th>

      <th>
        Required
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Item Name
      </td>

      <td>
        `Karen 2015`
      </td>

      <td>
        No
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Company
      </td>

      <td>
        `MacandDonalds`
      </td>

      <td>
        No
      </td>

      <td>
        Created if it doesn't exist. Leave this blank if you don't need to support multiple companies.
      </td>
    </tr>

    <tr>
      <td>
        Category
      </td>

      <td>
        `Laptop`
      </td>

      <td>
        Yes
      </td>

      <td>
        Created if it doesn't exist
      </td>
    </tr>

    <tr>
      <td>
        Location
      </td>

      <td>
        `San Diego`
      </td>

      <td>
        No
      </td>

      <td>
        Created if it doesn't exist
      </td>
    </tr>

    <tr>
      <td>
        Purchase Date
      </td>

      <td>
        `2015-01-12`
      </td>

      <td>
        No
      </td>

      <td>
        Can take any date format that can be translated by `strtotime()`
      </td>
    </tr>

    <tr>
      <td>
        Purchase Cost
      </td>

      <td>
        `2999.99` (without commas or currency symbols)
      </td>

      <td>
        No
      </td>

      <td>
        Cost of asset
      </td>
    </tr>
  </tbody>
</Table>

## Asset-Only Fields

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Field
      </th>

      <th>
        Example Data
      </th>

      <th>
        Required
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Full Name
      </td>

      <td>
        `Firstname Lastname`
      </td>

      <td>
        No
      </td>

      <td>
        No commas. First name first, last name last
      </td>
    </tr>

    <tr>
      <td>
        Email
      </td>

      <td>
        `you@example.com`
      </td>

      <td>
        No
      </td>

      <td>
        If empty, will be generated using the `email_format` and `domain` you provide in Admin > Settings
      </td>
    </tr>

    <tr>
      <td>
        Username
      </td>

      <td>
        `yourname.lastname`
      </td>

      <td>
        No
      </td>

      <td>
        If empty, will be generated using the `username_format` you provide in Admin > Settings
      </td>
    </tr>

    <tr>
      <td>
        Model Name
      </td>

      <td>
        `MBP Retina 13-inch`
      </td>

      <td>
        Yes
      </td>

      <td>
        Created if it doesn't exist
      </td>
    </tr>

    <tr>
      <td>
        Manufacturer
      </td>

      <td>
        `Apple`
      </td>

      <td>
        Yes
      </td>

      <td>
        Created if it doesn't exist
      </td>
    </tr>

    <tr>
      <td>
        Model Number
      </td>

      <td>
        `MacbookPro12,1`
      </td>

      <td>
        No
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Serial
      </td>

      <td>
        `C20095805496869045H6`
      </td>

      <td>
        No
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Asset Tag
      </td>

      <td>
        `KJH90890`
      </td>

      <td>
        Yes
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Notes
      </td>

      <td>
        `Karens old machine`
      </td>

      <td>
        No
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Image
      </td>

      <td>
        `Filename.jpg`
      </td>

      <td>
        No
      </td>

      <td>
        If Present, this is the basename of the image assocaited with the item.  **Images must be manually uploaded to public/uploads/assets**.
      </td>
    </tr>

    <tr>
      <td>
        Status
      </td>

      <td>
        `Ready to Deploy`
      </td>

      <td>
        No
      </td>

      <td>
        A status label applied to the item.  Created if it doesn't exist. If you leave this blank and provide a username, it will automatically be checked out to that user. If you leave this blank without a user, it will automatically be set to Ready to Deploy.
      </td>
    </tr>

    <tr>
      <td>
        Warranty months
      </td>

      <td>
        `15`
      </td>

      <td>
        No
      </td>

      <td>
        Time in months until warranty expires
      </td>
    </tr>

    <tr>
      <td>
        Checkout Type
      </td>

      <td>
        `user`
      </td>

      <td>
        No
      </td>

      <td>
        Should we checkout to a user or to a location?  Defaults to user, and user is implied if the field does not exist.
      </td>
    </tr>

    <tr>
      <td>
        Checkout Location
      </td>

      <td>
        `Planet Mars`
      </td>

      <td>
        No
      </td>

      <td>
        Name of Location to be checked out to if `checkout_type` is location.  This Location will be created if it does not exist.
      </td>
    </tr>

    <tr>
      <td>
        Order Number
      </td>

      <td>
        `PO-007`
      </td>

      <td>
        No
      </td>

      <td>
        The Purchase Order # for the asset. Will be shown next to Purchase Cost. This Purchase Order will be created if it does not exist.
      </td>
    </tr>

    <tr>
      <td>
        Supplier
      </td>

      <td>
        `Mike's Tech Shop`
      </td>

      <td>
        No
      </td>

      <td>
        Supplier name
      </td>
    </tr>
  </tbody>
</Table>

Asset tag is no longer required if you have auto-incrementing enabled, however if you'd like to generate incrementing asset tags via Excel for some reason, you can do so easily [using this helpful guide](https://smallbusiness.chron.com/increment-number-excel-32931.html). 

> 🚧 NOTE
>
> If you enter a status, the system will generate the status label for you, but you will have to go in and edit the status to make sure it has the appropriate attributes. For example, if an asset is "Archived Forever", you'll need to go into Admin > Status Labels and edit the attributes of the "Archived Forever" status label to reflect that it is in an archived state.

## Accessory-ONLY/Consumable-ONLY Fields

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Field
      </th>

      <th>
        Example Data
      </th>

      <th>
        Required
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Quantity
      </td>

      <td>
        `15`
      </td>

      <td>
        No
      </td>

      <td>
        Amount of item in stock.  Defaults to 1.
      </td>
    </tr>
  </tbody>
</Table>

## Importing Custom Fields

To import values for your custom fields, you MUST create the custom fields in Snipe-IT first. Once all of the custom fields you want to import to are created in Admin > Custom Fields, you can simply add additional columns to your CSV. Make sure the name of the Custom Field exactly matches your existing Custom Fields. Fields that cannot be matched will be skipped. 

**You'll still need to create Custom Fieldsets, assign your new Custom Fields to those field sets, and assign them to your newly imported models once you're done with your import.** We don't currently try to create your fields on the fly, or try to assign them to Custom Fieldsets and Asset Models because bad data could make a real mess of things if we did. Future versions will have a nicer Web UI interface that will allow you to handle some of those tasks on the import.

> 🚧 Custom Fields are stored as plain text
>
> Custom fields formatted as 'dates' should be in the format: YYYY-MM-DD.
>
> Custom fields formatted as 'Checkbox' should be written as `value1, value2, value3` - with a comma, and a space in between each value.

## What It Does

When you execute this command with a valid path to your CSV, the importer will:

* Split the user's name, creating `firstname` and `lastname`.
* If not user is provided, it assumes the asset is Ready to Deploy.
* If a user's name is provided, it assumes that asset is assigned to them
* If a user's name is provided but no email is provided, it will generate an email address using your domain and the pattern you specified in `email_format`
* Generate a password for the new user if a user's name is provided
* Create the user if they don't exist (based on their email address)
* Determine if the asset model exists based on Asset Model Name and Model Number combination
* Create the asset models, locations, category, etc if they don't currently exist, skip them if they do.
* If no user is provided, the asset gets created as ready to deploy instead of checked out to a user

## Limitations & Notes

The importer isn't very smart. It currently does not do any validation other than checking to see if the record already exists in the database. It doesn't know that `Dell Inspiron` is the same asset as `Dell Insprion`. The quality of your data will make a big difference in the results you get, so if there's a lot of inconsistency, you're going to end up with with duplicates because the app has no way of knowing what you **meant** from what you wrote.

## Exporting Comma-Delimited CSVs on Windows

This is most common for Windows users in non-US regions, but if your Excel export is generating CSVs that are separated by something other than commas (semicolons, tabs, etc), you'll have to make a configuration change on your Windows system to get it to export correctly.

* Edit your Regional Settings or Windows (Regions and Language).
* On the Formats tab hit Additional Settings....
* Change the List Separator to the character you want to use as your CSV separator.

![577](https://files.readme.io/c9da6cd-JSzto.png "JSzto.png")

Apply those changes, and now you can go back to Excel and save the file as a CSV. It should be saved using your chosen separator.
