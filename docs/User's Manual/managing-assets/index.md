---
title: Managing Inventory
excerpt: Manage assets, accessories, components, consumables, software licenses, and locations in Snipe-IT.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Assets in Snipe-IT are anything that have an asset tag. Asset tags are always unique, and are meant to be used with barcode labels affixed to the assets themselves - although it's perfectly fine to use Snipe-IT without ever using asset labels. Use Snipe-IT however works best for you. 

While assets have a set of required and optional fields, you can also create your own [Custom Fields](doc:custom-fields) for your assets to track additional information that Snipe-IT itself doesn't account for. 

## Best Practices

> 📘 Checking out assets to non-people
>
> While it is possible within Snipe-IT to check assets out to targets other than users, for example checking an asset out to a location, or another asset, we discourage this practice.

One of the primary benefits of using an asset management system is that you always have someone who is accountable for an item. A location cannot be held responsible if an asset is broken or goes missing, so it's disadvantageous to your accountability chain to assign assets to targets that are not actually people.

## Bulk inventory actions

In the web app, select rows using the checkboxes, choose a bulk action, and check which rows are still selected before clicking **Go**. The available actions depend on your permissions and the selected records. In menus that filter actions by row, choosing an action can deselect rows that are ineligible.

### Assets

From the asset list, use **Bulk Edit**, **Add Maintenance**, **Bulk Checkout**, **Bulk Checkin**, **Bulk Audit**, **Generate Labels**, or **Bulk Delete**. To bring back deleted assets, select them in **Assets > Deleted** and choose **Restore**. To archive assets, check them in first, then use **Bulk Edit** to apply a status label of the **Archived** type. Use **Bulk Edit** to choose an active status when you want to bring them back.

On an asset record, open **Licenses** and use **Checkin** on selected seats assigned to that asset.

#### Check in selected assets

Select checked-out assets in the asset list and choose **Bulk Checkin**. Review the assets before submitting. You can also apply a status or set a location for the batch.

### Accessories

Use **Bulk Edit** or **Delete** from the accessory list. To return several checkouts, open the accessory's **Checked Out** tab, select the checkouts, and choose **Checkin**. Check in any outstanding assignments before archiving the accessory.

### Components

Use **Bulk Edit** or **Delete** from the component list. On a component's **Assigned** tab, select assignments and choose **Checkin**. This returns the full quantity in each selected row. Check in any outstanding assignments before archiving the component.

### Consumables

Use **Bulk Edit** or **Delete** from the consumable list. On a consumable's **Assigned** tab, choose **Mark selected as consumed**. This permanently closes the selected distributions and leaves the remaining stock count as it was. Close outstanding distributions before archiving the consumable.

### Archive or restore accessories, components, and consumables

Use **Bulk Edit** and set **Archived** to **Yes**. If the items are requestable, set **Requestable** to **No** in the same edit. To unarchive items, open **Show Archived** and set **Archived** to **No**. To bring back deleted items, open **Show Deleted** and choose **Restore**.

### Licenses

From the license list, use **Delete** on eligible licenses with no assigned seats. If you have both check-in and delete permissions, **Check in seats and delete** returns the seats and deletes the selected licenses.

On a license record, open **Assigned** and use **Checkin** on selected seats, or use **Checkin All Seats** to return every assigned seat on that license. The bulk checkout button assigns available seats to eligible users with **Auto-Assign Licenses** enabled.

### Locations

In **Locations**, use **Bulk Edit** to update fields such as the parent location, manager, or country. To remove records, choose **Delete** and review the selection. Locations with child locations, assigned users, or linked inventory must be cleared of those associations first.

## Scan assets for check-in or audit

- Use **Assets > Quick Scan Checkin** to check assets in one at a time by scanning or entering their asset tags. You can also use serial numbers when Snipe-IT requires unique serials.
- Use **Assets > Bulk Audit** to scan or enter successive asset tags for an audit. You can use serial numbers when Snipe-IT requires unique serials, or choose **2D Barcode** when 2D barcodes are enabled.
