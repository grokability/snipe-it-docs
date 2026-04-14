---
title: /hardware/audit
excerpt: Mark an asset as audited
api:
  file: snipe-it-rest-api.json
  operationId: hardwareaudit
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  title: ''
  description: ''
  robots: noindex
---
# Mark an asset as audited

This endpoint allows you to mark an asset as audited.

<Code>
  ```http
  POST /hardware/audit
  ```

  ```json {"name":"request","title":"Request Body"}
  {
    "asset_tag": "ASSET-12345",
    "location_id": 1,
    "note": "Initial audit for new deployment.",
    "next_audit_date": "2024-12-31",
    "update_location": true
  }
  ```

  ```json {"name":"response","title":"Example Response"}
  {
    "status": "success",
    "message": "Asset ASSET-12345 marked as audited.",
    "data": {
      "asset_id": 123,
      "asset_tag": "ASSET-12345",
      "audited_by": "John Doe",
      "audit_date": "2023-11-15",
      "location_updated": true
    }
  }
  ```
</Code>

## Body Parameters

The following parameters can be included in the request body:

| Parameter           | Type    | Required | Description                                                                                              |
| :------------------ | :------ | :------- | :------------------------------------------------------------------------------------------------------- |
| `asset_tag`         | `string`| Yes      | The unique asset tag of the asset to be audited.                                                         |
| `location_id`       | `integer`| No       | The ID of the location to associate with this audit.                                                     |
| `note`              | `string`| No       | Any additional notes or comments regarding the audit.                                                    |
| `next_audit_date`   | `date`  | No       | The date when the next audit for this asset is scheduled (YYYY-MM-DD format).                            |
| `update_location`   | `boolean`| No       | Set to `true` if you wish to update the asset's current location as part of this audit.                  |

## Custom Fields

If a custom fieldset attached to the model of the asset currently being edited is configured to be updatable through an audit, you may include those custom fields in your request body as well.