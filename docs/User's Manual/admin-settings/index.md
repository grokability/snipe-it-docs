---
title: Admin Settings
excerpt: Find an admin setting or check your Snipe-IT instance's system information.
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
      slug: branding
      title: Branding
---
Superusers can open **Admin** from the gear icon in the top navigation. Use **Filter by setting keyword** to narrow the cards. For example, search for `labels`, `audit`, or `tokens`.

## Find a setting

| Admin card | What you can do |
| --- | --- |
| [Branding](doc:branding) | Set your logo, colors, and appearance. |
| [General Settings](doc:general-settings) | Set company scoping, default name formats, checkout rules, and dashboard preferences. |
| [Security](doc:security-1) | Set two-factor authentication, password rules, and trusted remote-user login. |
| [Groups](doc:groups) | Manage permission groups and see their members. |
| [Localization](doc:localization) | Set the default language, name and date formats, first day of the week, and currency. |
| [Notifications](doc:notifications) | Set alert recipients, checkout email copies, and audit and inventory thresholds. |
| [Integrations](doc:webhook-integration) | Configure the default check-in and checkout webhook and review companies with their own webhooks. |
| [Asset Tags](doc:asset-tags) | Configure automatically generated asset tags. |
| [Labels](doc:asset-labels) | Select or create a label template. Barcode options are also on this screen. [Barcodes](doc:barcodes) |
| [LDAP](doc:ldap-sync-login) | Set up directory login and synchronization with the LDAP wizard. |
| [Google](doc:google-workspace-login) | Enable Google Workspace sign-in using an OAuth client from Google. |
| [Sync Adapters](doc:sync-adapters) | Pull device inventory from supported systems and configure field mapping and write-back where supported. |
| [SAML](doc:saml) | Configure SAML sign-in and optional account creation on first sign-in. |
| [Backups & Restore](doc:backups) | Create or download backups and restore a backup archive. |
| [Login Attempts](doc:security-1#login-attempts) | Review recorded successful and failed sign-in attempts. |
| [OAuth & API](doc:oauth-api-settings) | Manage request filters, user API tokens, OAuth clients, and authorized applications. |
| [PHP](#system-information) | View PHP runtime details when application debug mode is enabled. |
| [Purge Deleted Records](doc:purge) | Permanently remove soft-deleted records. |

For a comparison of sign-in and directory provisioning options, see [Authentication & Sync Options](doc:authentication-sync-options).

## System Information

Scroll below the cards to check the Snipe-IT version, build and commit, PHP and Laravel versions, timezone, database driver, and the configured mail sender and reply-to addresses. This section also displays the API and SCIM base URLs, table preferences storage, and the configured [user impersonation](doc:managing-users#troubleshoot-as-another-user) accounts.

In debug mode, the **PHP** card opens more detailed runtime information. The System Information summary is available with debug mode off.
