---
title: /licenses/:id/seat/:seatId
excerpt: Checkin or checkout a license seat
api:
  file: snipe-it-v5-api.json
  operationId: licensesidseatseatid
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
[block:callout]
{
  "type": "warning",
  "body": "In order to check an asset out, you will need to provide an `assigned_to` ID to check the license seat out to the user, or an `asset_id` if assigned to an asset. Only one of these values should be provided.",
  "title": "NOTE:"
}
[/block]
Please note that you will have to query the licenses GET endpoint in order to determine what seat IDs are occupied or available. 

If you try to checkout a seat that is already checked out, it will be automatically checked in and checked out to the new value. If you set the BODY parameter to `null` and it was previously assigned, that license seat will be checked in.