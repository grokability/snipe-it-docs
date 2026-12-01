---
title: Getting Started
excerpt: Add a laptop and check it out to a person in Snipe-IT.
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
      slug: overview
      title: Inventory Basics
---
Start with one laptop and one person. Use a Snipe-IT account with permission to create assets and users and check out assets.

## 1. Add an asset

1. Open **Assets > List All** and select **Create New**.
2. Enter a unique **Asset Tag**, such as `LT-001`, or keep the generated tag if your instance provides one.
3. Select a **Model**. If the model doesn't exist yet, create it under **Settings > Asset Models** and select a category. If you need a laptop category, create an asset category under **Settings > Categories** first.
4. Set **Status** to **Ready to Deploy** or another deployable status. Leave the asset unassigned and select **Save**.

If you already have the laptop listed, use that record. To bring in a spreadsheet of assets, see [Importing Assets](doc:importing-assets).

## 2. Add the person receiving it

If the person already appears under **People > List All**, use their existing record. Otherwise, select **Create New**, enter their first name and a unique username, and select **Save**. Leave **This user can login** unchecked if they only need to receive assets.

## 3. Check out the asset

1. Open the asset from **Assets > List All** and select **Checkout**.
2. Under **Checkout to**, select **User**, choose the person, and select **Checkout**.
3. Return to the asset's record or find it in **Assets > List All**. Confirm that the person appears under **Checked out to**.

When the laptop comes back, open its record and select **Checkin Asset** to record the return.

## Dashboard and Calendar

If your permissions let you manage users or at least one type of inventory, your dashboard shows the records and actions you can access. Users who only have self-service access land on their assigned-items page after signing in.

The dashboard's **Today & Up Next** widget shows scheduled events for the next seven days. Open **Calendar** in the sidebar for a fuller view and use the event-type filters to focus on what you need. Events include asset audits and expected check-ins, asset end-of-life and warranty dates, license expirations and terminations, user end dates, maintenance, and [dated checkout requests](/docs/requestable-assets).

## What to read next

- [Inventory Basics](doc:overview) explains asset tags, status labels, and how other items are tracked.
- [Importing](doc:importing) covers bringing in records from spreadsheets.
- [Authentication & Sync Options](doc:authentication-sync-options) covers bringing in people and devices from other systems.
