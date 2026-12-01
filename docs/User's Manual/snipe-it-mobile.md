---
title: Snipe-IT Mobile
excerpt: Sign in, scan inventory, check items in and out, and audit assets from your phone.
deprecated: false
hidden: false
metadata:
  robots: index
---
Snipe-IT Mobile is our official app for working with your Snipe-IT inventory from your phone. Use it to look up users and inventory, scan labels, check equipment in and out, and audit assets. The tabs and actions available to you depend on your Snipe-IT permissions.

## Get the app

Our mobile app is in beta on iOS and Android.

- [iPhone and iPad on TestFlight](https://testflight.apple.com/join/3B3YcWph)
- [Android on Google Play](https://play.google.com/store/apps/details?id=com.grokability.snipeitmobile)

## Connect to Snipe-IT

Use OAuth for browser sign-in. Snipe-IT Mobile automatically looks for a mobile OAuth client on Snipe-IT 8.5 and later.

1. Open the app, enter the HTTPS address of your Snipe-IT instance, and tap **Continue**.
2. Tap **Login** and sign in to Snipe-IT in the browser.

### Sign in with an API token

When Snipe-IT Mobile can't find a mobile OAuth client, it shows the **API Token** field. [Generate a Snipe-IT API token](https://snipe-it.readme.io/reference/generating-api-tokens), paste it into the field, and tap **Login with Token**.

If your admin has configured an OAuth client manually, tap **Try OAuth anyway**, enter the **Client ID** they give you, and tap **Login**.

## Scan a label

Tap **Scan** in the tab bar and allow camera access. Point the camera at the label, then tap the highlighted code on screen. Turn on **Quick Scan** to open a matching record automatically, or use **Flashlight** to light up the label.

The scanner opens matching assets and recognizes Snipe-IT QR links to accessories and consumables on the instance you're signed into. When an asset code has multiple matches, tap **Search Assets** to look through the results.

## Work with assets

- In **Assets**, use the search bar or tap the funnel icon, choose your filters, and tap **Apply Filters**.
- To add an asset, tap the plus icon, fill in the form, and tap **Create Asset**. To edit an existing asset, open it, tap the pencil icon, and tap **Save Changes** when you're done.
- To assign an asset, open it and tap **Check Out**. Choose a status and a user, location, or other asset, then tap **Checkout** to save. To return an assigned asset, tap **Check In**, review the form, and tap **Checkin**.

## Look up users and other inventory

In **Users**, search for a person and open their record to see their assigned assets, accessories, consumables, and licenses. **History** shows their activity when you have reporting access.

| Under More | What you can do |
| --- | --- |
| **Accessories** | Browse, view, edit, check out, and check in accessories. |
| **Consumables** | Browse, view, edit, and check out consumables. |
| **Components** and **Licenses** | Browse records and see inventory details in the list. |
| **Reports > Activity Report** | Browse activity and open individual entries. |

Superusers also see **Recent Activity** on **Home**.

## Audit assets

On **Home**, open **Audit Dashboard** in the **Audit** card to see **Audit Due** and **Audit Overdue**. Tap an asset in either list, or tap **Scan to Audit** and scan its label. Review the asset, add any location change, next audit date, or notes, and tap **Submit Audit**. You can also start from **Audit** on an asset's record.

When scanning several assets, each **Submit Audit** saves that asset's audit. Open **View Session** from **Audit Dashboard** to review the assets you've audited, and tap **End Session** when you're done.

## Settings and updates

Under **More > Settings**, use **Refresh Permissions** after an admin changes your access. You can also manage **Error Reporting**, toggle **Enable sound effects** for **Quick Scan**, or tap **Logout** to sign out.

On **Home**, scroll to the app version and tap **Check for updates**. When an in-app update is ready, tap **Update ready · Tap to apply**.

## Get help

If the app cannot connect, check that your phone can reach your Snipe-IT instance. For token sign-in, check that your token is still valid. If a tab or action is missing, check your Snipe-IT permissions with your admin.

Use [Snipe-IT Mobile Discussions](https://github.com/grokability/snipe-it-mobile/discussions) to ask questions, suggest features, or report bugs. In the app, **More > Help & Support > Report a bug** opens the bug report form in GitHub Discussions.
