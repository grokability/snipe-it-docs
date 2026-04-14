---
title: /hardware/:id/checkout
excerpt: Checkout an asset to a user, location or another asset
api:
  file: snipe-it-rest-api.json
  operationId: hardware-checkout
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
An asset ID and checkout_to_type is always required, in addition to *one* of the following:

- assigned_user
- assigned_asset
- assigned_location