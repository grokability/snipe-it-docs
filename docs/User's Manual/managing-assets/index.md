---
title: Managing Assets
excerpt: ''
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

## Check in selected assets

Select checked-out assets in the asset list and choose **Bulk Checkin** from the bulk actions. Review the selected assets before submitting. If the form offers a location change, choose a location to apply as part of the check-in.

## Scan assets for check-in or audit

- Use **Assets > Quick Scan Checkin** to check assets in one at a time by scanning or entering their asset tags. You can also use serial numbers when Snipe-IT requires unique serials.
- Use **Assets > Bulk Audit** to scan or enter successive asset tags for an audit. You can use serial numbers when Snipe-IT requires unique serials, or choose **2D Barcode** when 2D barcodes are enabled.
