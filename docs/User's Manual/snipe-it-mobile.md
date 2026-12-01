---
title: Snipe-IT Mobile
excerpt: Install and connect Grokability's official Snipe-IT mobile app.
deprecated: false
hidden: false
metadata:
  robots: index
---
Snipe-IT Mobile is Grokability's official companion app for Snipe-IT. Use it to look up assets, scan barcodes, and check assets in or out from your phone.

## Get the app

Our mobile app is in beta on iOS and Android.

- [iPhone and iPad on TestFlight](https://testflight.apple.com/join/3B3YcWph)
- [Android on Google Play](https://play.google.com/store/apps/details?id=com.grokability.snipeitmobile)

## Connect to Snipe-IT

Use OAuth for browser sign-in. Snipe-IT Mobile automatically looks for a mobile OAuth client on Snipe-IT 8.5 and later.

1. Open the app, enter the HTTPS address of your Snipe-IT instance, and tap **Continue**.
2. Tap **Login** and sign in to Snipe-IT in the browser.
3. Once you're back in the app, open an asset from the list or use the scanner. Allow camera access when prompted to scan a barcode.

### Sign in with an API token

When Snipe-IT Mobile can't find a mobile OAuth client, it shows the **API Token** field. [Generate a Snipe-IT API token](https://snipe-it.readme.io/reference/generating-api-tokens), paste it into the field, and tap **Login with Token**.

If your admin has configured an OAuth client manually, tap **Try OAuth anyway**, enter the **Client ID** they give you, and tap **Login**.

## Get help

If the app cannot connect, check that your phone can reach your Snipe-IT instance. If you signed in with an API token, check that it is still valid. If you can sign in but an asset or action is missing, check your Snipe-IT permissions with your admin.

Follow the [official mobile app Discord channel](https://discord.com/channels/849770616521359401/1430282366995267584) for updates, or visit the [Snipe-IT Mobile repository](https://github.com/grokability/snipe-it-mobile).
