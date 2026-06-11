---
title: Data Normalization
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: fix-double-escaped-text
      title: Fix Double-Escaped Text
      type: basic
    - slug: fix-missing-assigned-type
      title: Fix Missing Assigned Type
      type: basic
    - slug: fix-bulk-accessories-logs
      title: Fix Bulk Accessories Logs
      type: basic
    - slug: purging-soft-deletes
      title: Purging Soft-Deletes
      type: basic
    - slug: regenerate-asset-tags
      title: Regenerate Asset Tags
      type: basic
    - slug: convert-unencrypted-custom-fields
      title: Convert Unencrypted Custom Fields
      type: basic
    - slug: migration-uploads
      title: Moving Uploads
      type: basic
    - slug: location-scoping-check
      title: Location Scoping Check
      type: basic
---
These tools allow you to normalize data that might be missing or incorrect. (See the linked list below.)

In the off chance you end up with duplicated asset tags (manual twiddling is the most common reason), you can run this query via mySQL:

```mysql
SELECT id, asset_tag, assigned_to, assigned_type, created_at, updated_at from assets where asset_tag IN (SELECT asset_tag FROM assets WHERE deleted_at IS NULL GROUP BY asset_tag HAVING COUNT(*) > 1);
```

The resulting records are the ones that are duplicates.&#x20;
