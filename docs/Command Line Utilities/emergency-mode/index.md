---
title: 🛟 Emergency Mode
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: logout-all-sessions
      title: Logout All Sessions
      type: basic
    - slug: key-rotation
      title: Key Rotation
      type: basic
    - slug: create-an-admin
      title: Create an Admin
      type: basic
---
These tools are generally considered "break glass in case of emergency", for example if you get locked out of your system because of an LDAP sync gone wrong, if your `APP_KEY` gets exposed, etc.

## Locked out by SAML

If a SAML configuration problem locked you out, run this command from your Snipe-IT directory to disable SAML:

```bash
php artisan snipeit:saml-disable
```

Sign in with a local account, then review your [SAML settings](doc:saml).

## Locked out by LDAP

If an LDAP configuration problem locked you out, run this command from your Snipe-IT directory to disable LDAP:

```bash
php artisan snipeit:ldap-disable
```

The command turns off the **Enable LDAP** setting and keeps your saved configuration. Sign in with a local account, then correct your [LDAP settings](doc:ldap-sync-login) before enabling LDAP again.
