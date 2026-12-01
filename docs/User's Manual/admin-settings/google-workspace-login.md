---
title: Google Workspace Login
excerpt: Let users with existing Snipe-IT accounts sign in with Google Workspace.
deprecated: false
hidden: false
metadata:
  robots: index
---
Open **Admin > Google** to configure **Google Workspace Login Settings**. Each user needs an active Snipe-IT account whose **Username** exactly matches their Google Workspace email address. Create or import those accounts before users try to sign in.

## Configure Google sign-in

1. Copy the **Redirect URL** shown in Snipe-IT. It ends in `/google/callback` and uses your instance's configured application URL.
2. In Google Auth Platform, configure the app's consent and audience settings. Create an OAuth client of type **Web application**, and add the URL you copied under **Authorized redirect URIs**. [Google's OAuth setup instructions](https://developers.google.com/identity/protocols/oauth2/web-server#creatingcred)
3. In **Admin > Google**, enter the **Client ID** and **Client Secret**. Select **Enable users to login with Google Workspace** and save.
4. Open the Snipe-IT login page in a separate browser session and choose **Login with Google Workspace**. Test with an account that meets the username requirement.

If Google reports `redirect_uri_mismatch`, compare the complete URI in its OAuth client settings with the **Redirect URL** shown in Snipe-IT. If Google sign-in succeeds but Snipe-IT rejects the login, confirm that the matching Snipe-IT username exists and is active.

For other ways to sign in or populate user accounts ahead of time, see [Authentication & Sync Options](doc:authentication-sync-options).
