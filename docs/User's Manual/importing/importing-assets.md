---
title: Importing Assets
deprecated: false
hidden: false
metadata:
  robots: index
---
You can **[find a sample CSV to start from in the source on Github](https://github.com/grokability/snipe-it/tree/master/sample_csvs)**.

<Image align="center" src="https://files.readme.io/545a45fb78cbf95e96e730c7bbd5b37f76ed07e7f57f49126ea0676655d40696-frame_generic_light-19.png" />

# Mapping Asset Fields

<br />

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Field
      </th>

      <th>
        Example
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
        ID
      </td>

      <td>
        `123`
      </td>

      <td>
        No
      </td>

      <td>
        **ID is only required if you are updating the asset's Asset Tag**, otherwise the asset tag will be used to lookup the asset.
      </td>
    </tr>

    <tr>
      <td>
        Asset Tag
      </td>

      <td>
        `GROK-12782`
      </td>

      <td>
        On Update
      </td>

      <td>
        Asset Tag will be used to lookup the asset to create it if it doesn't already exist, and update it if it does. If asset ID is provided in the CSV, it will supersede the asset tag.

        If you have Asset Tag Auto-Incrementing turned on in your `Admin Settings > Asset Tags`, this field can be omitted and tags will be out-generated for you on creation.
      </td>
    </tr>

    <tr>
      <td>
        Name
      </td>

      <td>
        `Alison's Macbook Pro`
      </td>

      <td>
        No
      </td>

      <td>
        A common name for the device. This often changes over time.
      </td>
    </tr>

    <tr>
      <td>
        Serial
      </td>

      <td>
        `CN985796786987`
      </td>

      <td>
        No
      </td>

      <td>
        Serial number for the specific device.
      </td>
    </tr>

    <tr>
      <td>
        Model Name
      </td>

      <td>
        `Macbook Air`
      </td>

      <td>
        On Create
      </td>

      <td>
        The name of the asset model the asset belongs to. If the model name does not exist in Snipe-IT already, it will be created.
      </td>
    </tr>

    <tr>
      <td>
        Model Number
      </td>

      <td>
        `Macbook Pro 12,1`
      </td>

      <td>
        No
      </td>

      <td>
        The model number of the asset, associated with the Model Name above.
      </td>
    </tr>

    <tr>
      <td>
        Category
      </td>

      <td>
        `Laptops`
      </td>

      <td>
        On Create
      </td>

      <td>
        The category the asset model should be created within. The category will be created if it does not exist.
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
        On Create
      </td>

      <td>
        The status label the asset should be assigned. If the import is intending to create and checkout assets at one time, this should be a deployable status label.
      </td>
    </tr>

    <tr>
      <td>
        Notes
      </td>

      <td>
        `Created via importer - new batch of Chromebooks for Sept 2025`
      </td>

      <td>
        No
      </td>

      <td>
        A note field you wish to have associated with the asset.
      </td>
    </tr>

    <tr>
      <td>
        Requestable
      </td>

      <td>
        `1` or `Yes`
      </td>

      <td>
        No
      </td>

      <td>
        Whether or not users may request this asset.
      </td>
    </tr>

    <tr>
      <td>
        Warranty Months
      </td>

      <td>
        `36`
      </td>

      <td>
        No
      </td>

      <td>
        Numeric value for the number of months this item is under warranty.
      </td>
    </tr>

    <tr>
      <td>
        BYOD
      </td>

      <td>
        `1` or `Yes`
      </td>

      <td>
        No
      </td>

      <td>
        Whether this device is BYOD ("bring your own device"). While some organizations choose not to track BYOD devices, some do, as they may still be subject to specific terms and conditions of use within the organization.
      </td>
    </tr>

    <tr>
      <td>
        Last Checkin
      </td>

      <td>
        `2024-01-23`
      </td>

      <td>
        No
      </td>

      <td>
        Date of last checkin. Normally Snipe-IT will handle these dates for you as you c heck items in and out, but this is available in case you need to add new assets where that information hasn't yet been tracked in Snipe-IT.

        If provided, this value should be in `YYYY-MM-DD` format.
      </td>
    </tr>

    <tr>
      <td>
        Last Checkout
      </td>

      <td>
        `2025-08-25`
      </td>

      <td>
        No
      </td>

      <td>
        Date of last checkout. Normally Snipe-IT will handle these dates for you as you check items in and out, but this is available in case you need to add new assets where that information hasn't yet been tracked in Snipe-IT.

        If provided, this value must be in `YYYY-MM-DD` format.
      </td>
    </tr>

    <tr>
      <td>
        Expected Checkin
      </td>

      <td>
        `2025-11-10`
      </td>

      <td>
        No
      </td>

      <td>
        Date the asset is expected to be checked in.

        If provided, this value must be in `YYYY-MM-DD` format.
      </td>
    </tr>

    <tr>
      <td>
        Last Audit Date
      </td>

      <td>
        `2023-03-09`
      </td>

      <td>
        No
      </td>

      <td>
        Date of last audit. Note that this will NOT trigger an audit event with associated notifications and logging, it will simply update the date value.

        If provided, this value must be in `YYYY-MM-DD` format.
      </td>
    </tr>

    <tr>
      <td>
        Next Audit Date
      </td>

      <td>
        `2024-03-09`
      </td>

      <td>
        No
      </td>

      <td>
        Date of next audit. Note that this will NOT trigger an audit event with associated notifications and logging, it will simply update the value.

        If provided, this value must be in `YYYY-MM-DD` format.
      </td>
    </tr>

    <tr>
      <td>
        EOL Date
      </td>

      <td>
        `2025-10-11`
      </td>

      <td>
        No
      </td>

      <td>
        EOL ("end of life") date. While Snipe-IT normally calculates this for you based on other settings, you can override it here.

        If provided, this value must be in `YYYY-MM-DD` format.
      </td>
    </tr>

    <tr>
      <td>
        Location
      </td>

      <td>
        `Lisbon`
      </td>

      <td>
        No
      </td>

      <td>
        The name of the location of the asset.
      </td>
    </tr>

    <tr>
      <td>
        Order Number
      </td>

      <td>
        `39857958`
      </td>

      <td>
        No
      </td>

      <td>
        Order number associated with the asset.
      </td>
    </tr>

    <tr>
      <td>
        Purchase Cost
      </td>

      <td>
        `5590.00`
      </td>

      <td>
        No
      </td>

      <td>
        Cost of the asset. If provided, this value should not include currency symbols or commas, and should be in the `XXXX.XX` format.
      </td>
    </tr>

    <tr>
      <td>
        Purchase Date
      </td>

      <td>
        `2023-01-02`
      </td>

      <td>
        No
      </td>

      <td>
        Date the asset was purchased.

        If provided, this value must be in the `YYYY-MM-DD` format.
      </td>
    </tr>

    <tr>
      <td>
        Default Location
      </td>

      <td>
        `Lisbon`
      </td>

      <td>
        No
      </td>

      <td>
        The name of the location the asset is in when it is not checked out.
      </td>
    </tr>

    <tr>
      <td>
        Checkout Type
      </td>

      <td>
        `user` or `location`
      </td>

      <td>
        No
      </td>

      <td>
        What type of object the asset is being checked out to.
      </td>
    </tr>

    <tr>
      <td>
        Checkout Target
      </td>

      <td>
        `jsmith`
      </td>

      <td>
        No
      </td>

      <td>
        The `username` of the user the asset is being checked out to or the `name` of the location the asset is being checked out to.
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
        Supplier name associated with the asset.
      </td>
    </tr>

    <tr>
      <td>
        Manufacturer
      </td>

      <td>
        `Apple, Inc`
      </td>

      <td>
        No
      </td>

      <td>
        Manufacturer of the asset. This manufacturer will be created if it does not exist.
      </td>
    </tr>

    <tr>
      <td>
        Company
      </td>

      <td>
        `Grokability, Inc`
      </td>

      <td>
        No
      </td>

      <td>
        The company name (in `Settings > Companies`) the asset should be associated with.
      </td>
    </tr>
  </tbody>
</Table>

Asset tag is no longer required if you have auto-incrementing enabled, however if you'd like to generate incrementing asset tags via Excel for some reason, you can do so easily [using this helpful guide](https://smallbusiness.chron.com/increment-number-excel-32931.html).

<Callout icon="🚧" theme="warn">
  If you enter a status, the system will generate the status label for you, but you will have to go in and edit the status to make sure it has the appropriate attributes. For example, if an asset is "Archived Forever", you'll need to go into Admin > Status Labels and edit the attributes of the "Archived Forever" status label to reflect that it is in an archived state.
</Callout>

# Fields to Map for Checkout on Import

If you wish to checkout assets on import, you will need to map these additional fields:

| Field         | Example | Notes                                                                                                                      |
| :------------ | :------ | :------------------------------------------------------------------------------------------------------------------------- |
| Checkout Type | `user`  | The type of object the asset is being checked out to, `user` or `location`. `user` is implied if this field is left blank. |

# Mapping Fields for Checkout to User

If the user already exists in the system and you would like to check an asset out to them, you can simply provide the username. If the user does not exist in the system, you will need to provide the full name, username, etc.

| Field     | Example              | Notes                                                                                                                 |
| :-------- | :------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| Full Name | `Jane Smith`         | Full name of the user Snipe-IT will create and check the asset out to.                                                |
| Username  | `jsmith`             | Username of the user Snipe-IT will create and check the asset out to if they do not already exist in the system.      |
| Email     | `jsmith@example.org` | Email address of the user Snipe-IT will create and check the asset out to if they do not already exist in the system. |

# Mapping Fields for Checkout to Location

| Field         | Example    | Notes                                          |
| :------------ | :--------- | :--------------------------------------------- |
| Location Name | `Room 123` | Location will be created if it does not exist. |

# Importing Custom Fields

To import values for your custom fields, you MUST create the custom fields in Snipe-IT first. Once all of the custom fields you want to import to are created in Admin > Custom Fields, you can simply add additional columns to your CSV. Make sure the name of the Custom Field exactly matches your existing Custom Fields. Fields that cannot be matched will be skipped.

**You'll still need to create Custom Fieldsets, assign your new Custom Fields to those field sets, and assign them to your newly imported models once you're done with your import. **

We don't currently try to create your fields on the fly, or try to assign them to Custom Fieldsets and Asset Models because bad data could make a real mess of things if we did. Future versions will have a nicer Web UI interface that will allow you to handle some of those tasks on the import.

> 🚧 Custom Fields are stored as plain text
>
> Custom fields formatted as 'dates' should be in the format: `YYYY-MM-DD`.
>
> Custom fields formatted as 'Checkbox' should be written as `value1, value2, value3` - with a comma, and a space in between each value.
