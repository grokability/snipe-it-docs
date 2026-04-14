---
title: /licenses/:id/seats/:seat_id
excerpt: Update user or asset a license is checked-out to (Check-in/Check-out)
api:
  file: snipe-it-rest-api.json
  operationId: put_licenses{id}seats{seat_id}
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
> ❗️ assigned\_to and asset\_id should be NULL for checkin!
>
> You need to send a JSON `null` for both `assign_to` as well as `asset_id` to the API in order to check-in a License Seat.
>
> Otherwise, only use **one** of `assign_to` or `asset_id` to check out a License Seat