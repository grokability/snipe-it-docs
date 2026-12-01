---
title: Inventory Basics
excerpt: Learn how assets, tags, status labels, and other inventory items work.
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
      slug: getting-started
      title: Getting Started
---
Learn how Snipe-IT tracks individual assets and other inventory items. For a hands-on example, [check out your first asset](doc:getting-started).

# Assets

Assets are anything important enough to warrant an asset tag, where the specific device really matters. Laptops, desktops, mobile phones, tablets, etc are common items that would qualify as "assets". All assets must have a unique asset tag.

Assets can be checked out to people (preferred), locations, or other assets. As mentioned elsewhere in the documentation, we generally recommend against checking assets out to non-people, as locations and other assets cannot be help responsible in the event of damage, theft, or loss.

## Asset Tags

Asset tags are a unique identifier for assets within your system. **Each one must be unique**, and is often used in conjunction with [Asset Labels](doc:asset-labels). They identify each unique piece of hardware so that you know which specific device it is.

For users who don't need asset labels, the unique serial number of each device is often used as the asset tag, or you can turn on auto-incrementing asset tags in **Admin > Settings**, which will generate a unique asset tag for you when you create new assets.

## Checkin/Checkout

Checking in and checking out are two primary concepts within Snipe-IT. When you checkout an asset, license or accessory, you’re marking them as being in the possession of someone else. This means that they cannot subsequently be checked out to another person until they are checked back in. This prevents “double-booking” assets, where one asset has been promised to or assigned to multiple people.

When an employee leaves your company, or if an asset, license or accessory is not functioning properly, you would check it back in. Checking it back in indicates that it’s back in your possession, or potentially out for repair. It’s up to you to decide what status to assign it, based on the condition of the asset.

## Status Labels

Status labels are used to describe the state of the asset. You can add as many status labels as you’d like. Each status label will have one of four characteristics that describe the **state** of assets with that status label:

| Status Label Type | Description                                                                           |
| :---------------- | :------------------------------------------------------------------------------------ |
| Undeployable      | These assets cannot be assigned                                                       |
| Deployable        | These assets _can_ be assigned (or _are_ currently assigned)                          |
| Archived          | These assets cannot be assigned, and will only show up in the Archived view           |
| Pending           | These assets can not _yet_ be assigned, but they eventually will be (re-imaging, etc) |

Use status labels however you see fit. You can just keep the starter labels we set up for you, or you can flesh out a detailed set of statuses that will make sure your team always knows exactly what’s going on with each asset.

If you set up your status labels well, they can be enormously useful. A status label that is a pending label named “Awaiting Re-Imaging” tells your team that this item can’t be deployed because it’s still in the re-imaging stage and isn’t ready yet. Once it’s ready, your team can update the status to “Ready to Deploy”, and then it’s added to the pool of available deployable resources.

*_Once an asset that belongs to a status that is "Deployable" is assigned to a user, it assumes the meta status of "Deployed"._

## Bulk actions for assets

From the asset list, use **Bulk Edit**, **Add Maintenance**, **Bulk Checkout**, **Bulk Checkin**, **Bulk Audit**, **Generate Labels**, or **Bulk Delete**. To bring back deleted assets, select them in **Assets > Deleted** and choose **Restore**. To archive assets, check them in first, then use **Bulk Edit** to apply a status label of the **Archived** type. Use **Bulk Edit** to choose an active status when you want to bring them back.

On an asset record, open **Licenses** and use **Checkin** on selected seats assigned to that asset.

### Check in selected assets

Select checked-out assets in the asset list and choose **Bulk Checkin**. Review the assets before submitting. You can also apply a status or set a location for the batch.

### Scan assets for check-in or audit

- Use **Assets > Quick Scan Checkin** to check assets in one at a time by scanning or entering their asset tags. You can also use serial numbers when Snipe-IT requires unique serials.
- Use **Assets > Bulk Audit** to scan or enter successive asset tags for an audit. You can use serial numbers when Snipe-IT requires unique serials, or choose **2D Barcode** when 2D barcodes are enabled.

# Accessories

Accessories are generally anything you'd have one or more of where the item itself isn't that special, so it doesn't need an asset tag. Keyboards, mice, etc generally fit well into this category.

Accessories can be checked out to people or to assets.

## Bulk actions for accessories

Use **Bulk Edit** or **Delete** from the accessory list. To return several checkouts, open the accessory's **Checked Out** tab, select the checkouts, and choose **Checkin**. Check in any outstanding assignments before archiving the accessory. You can also [archive or restore these items](#archive-or-restore-accessories-components-and-consumables).

# Components

Components are generally things like RAM, hard drives for a RAID system, and so on. These are items that get checked out to an asset.

## Bulk actions for components

Use **Bulk Edit** or **Delete** from the component list. On a component's **Assigned** tab, select assignments and choose **Checkin**. This returns the full quantity in each selected row. Check in any outstanding assignments before archiving the component. You can also [archive or restore these items](#archive-or-restore-accessories-components-and-consumables).

# Consumables

Consumables are items that get... well, consumed. Printer paper, toner, and so on would be examples of consumables. Consumables can only be checked out to people, and they do not get checked back in.

## Bulk actions for consumables

Use **Bulk Edit** or **Delete** from the consumable list. Before archiving a consumable, close any outstanding distributions. See how to [archive or restore these items](#archive-or-restore-accessories-components-and-consumables).

### Mark consumables as consumed

On a consumable's **Assigned** tab, choose **Mark as consumed** for a single distribution, or select several and choose **Mark selected as consumed**. This permanently closes the distributions and leaves the remaining stock count as it was.

# Licenses

Track software licenses by seat. Seats can be assigned to users or assets.

## Bulk actions for licenses

From the license list, use **Delete** on eligible licenses with no assigned seats. If you have both check-in and delete permissions, **Check in seats and delete** returns the seats and deletes the selected licenses.

### Check in license seats

On a license record, open **Assigned** and use **Checkin** on selected seats, or use **Checkin All Seats** to return every assigned seat on that license.

### Check out license seats

The bulk checkout button on the license record assigns available seats to eligible users with **Auto-Assign Licenses** enabled.

# Locations

Use locations to track where inventory is kept or assigned. Locations can have a parent location, such as a building for several rooms. To create locations from a CSV, see [Importing Locations](doc:importing-locations-gui).

## Bulk actions for locations

In **Locations**, use **Bulk Edit** to update fields such as the parent location, manager, or country. To remove records, choose **Delete** and review the selection. Locations with child locations, assigned users, or linked inventory must be cleared of those associations first.

# Misc

## Using bulk actions

In the web app, select rows using the checkboxes, choose a bulk action, and check which rows are still selected before clicking **Go**. The available actions depend on your permissions and the selected records. In menus that filter actions by row, choosing an action can deselect rows that are ineligible.

## Archive or restore accessories, components, and consumables

Use **Bulk Edit** and set **Archived** to **Yes**. If the items are requestable, set **Requestable** to **No** in the same edit. To unarchive items, open **Show Archived** and set **Archived** to **No**. To bring back deleted items, open **Show Deleted** and choose **Restore**.

## Color Tags

Several sections of Snipe-IT allow you to customize a color tag associated with the entry. These are entirely optional, and allow you to use the color picker to show a square indicator next to the entry in list and detail views. This can be helpful if you use specifically colored labels for different locations, departments, etc.

<Image align="center" border={false} src="https://files.readme.io/17ae40ce6a983ad8e7d666bb8d1af97ee124eac21a024e722d35df4a368aec37-Screenshot_2025-11-20_at_1.44.48_PM.png" />

<Image align="center" border={false} src="https://files.readme.io/e508c028a290c33e58cd03b87b8d52eeef7d0d2987443b8d2b17c63a24b5821b-frame_generic_light-15.png" />

You can use these selectively, or not at all. Only entries with color tags will show the colored box:

<Image align="center" border={false} src="https://files.readme.io/591b42195dd300af0d86304593a977b1c6d2d76e0501c8eaf5d6ed4a67cf379b-frame_generic_light-16.png" />

In the dropdown selection lists, if an entry has an image associated, it will appear next to the entry. If there isn't an associated image, the color will show up in a square box. If the entry has neither an image or a color, the entry value will be displayed without either.

<Image align="center" border={false} src="https://files.readme.io/564f0c8a49694c5c50bbd1737cbe549f25c3fb00838d5cffef0e2acec591f728-Screenshot_2025-11-20_at_1.52.45_PM.png" />

<Image align="center" border={false} src="https://files.readme.io/0d42b4d4dbc0f746fb2b94e3b523cc4e02bb37eb1dcfa9967484bdc1a31b50c0-frame_generic_light-17.png" />

## Column Selection

In most of the table-based interfaces in Snipe-IT, you have the option of showing or hiding specific columns, so that columns you don't care as much about don't take up space on your screen, and columns you do care about are easily visible.

To use this feature, simply click on the icon that looks like a split-pane window in the top-right of the table interface. Checking and unchecking the checkmarks next to the column name will show and hide the columns accordingly. Where the column menu shows drag handles, use them to change the column order.

<Image border={false} src="https://files.readme.io/47345f3-Screen_Shot_2018-03-07_at_2.02.02_PM.png" title="Screen Shot 2018-03-07 at 2.02.02 PM.png" />

## Advanced Search and Saved Searches

On tables that offer **Advanced Search**, add the fields you want to filter on. Choose each field's comparison and enter its value. Use **AND** to require all conditions or **OR** to match any condition, then apply the filters. Remove an individual filter from the table or clear the search to start again.

Copy the filtered page's URL to share it. The recipient sees the results their permissions allow. To keep a search for your own use, choose **Save search as**, give it a name, and reopen it from **Saved searches** on that table. The same menu lets you rename or delete your saved searches.

## Adjust inventory quantities

Open an accessory, component, or consumable and choose **Adjust Quantity**. Enter a positive amount to add stock or a negative amount to remove it. Enter zero to record an audit entry without changing stock. Add a reason and an order number as applicable. The change is recorded in the item history. To require a reason every time, enable **Require Notes on Quantity Adjustments** in **General Settings**.

## Reports

Open **Reports > List All** to see the available reports. Use **Custom Asset Report**, **Custom Component Report**, or **Custom Consumable Report** to choose columns and filters for that inventory type. Save a report template if you need to run the same report again.

### Find assets by department

Open **Reports > Custom Asset Report**, choose a **Department** filter, and export the results as a CSV.

## Detail pages

The info panel on a record's detail page groups key information together. Use the copy icon next to a value to copy it, or collapse the panel to give the table more space. On narrow screens, the tabs can appear in a dropdown.

## Maintenance types

Open **Maintenances > Maintenance Types** to manage the choices available when recording asset maintenance. View recorded work under **Maintenances > List All**.
