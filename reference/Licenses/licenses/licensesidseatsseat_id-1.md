---
title: /licenses/:id/seats/:seat_id
excerpt: Update user or asset a license is checked-out to (Check-in/Check-out)
api:
  file: snipe-it-rest-api.json
  operationId: licensesidseatsseat_id-1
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
  "type": "danger",
  "title": "assigned_to and asset_id should be NULL for checkin!",
  "body": "You need to send a JSON `null` for both `assign_to` as well as `asset_id` to the API in order to check-in a License Seat.\n\nOtherwise, only use **one** of `assign_to` or `asset_id` to check out a License Seat"
}
[/block]