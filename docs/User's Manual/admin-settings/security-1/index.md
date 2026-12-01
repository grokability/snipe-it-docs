---
title: Security Options
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Open **Admin > Security** to configure two-factor authentication, password rules, and trusted remote-user login.

<Image align="center" src="https://files.readme.io/ac1d24e915b42f055ebbd6b13c52176b934f3945dcab6d93da2e1000d136b087-frame_generic_light-6.png" />

## Enable Two-Factor

Under **Enable Two Factor**, choose **Disabled**, **Selective (Users can enable or disable if permitted)**, or **Required for all users**.

For a more in-depth walkthrough of how two-factor authentication works in Snipe-IT, [click here](/docs/google-two-factor).

## SAML

Open the separate **SAML** card on the Admin screen to configure SAML sign-in. [SAML setup](doc:saml)

## Password Minimum Characters

> 🚧 Note
>
> If your user's passwords are managed via LDAP, you should manage password policies through your LDAP policies, since LDAP users will not be able to change their Snipe-IT passwords through the Snipe-IT UI.

This setting allows you to set a minimum number of characters for user passwords. The minimum permitted value is 8.

## Prevent Common Passwords

Activating this setting will disallow users from using passwords from the [top 10,000 passwords reported in breaches](https://www.wired.com/2013/12/web-semantics-the-ten-thousand-worst-passwords/).

## Password Complexity

Choose which rules to enforce. You can require letters, numbers, symbols, and both uppercase and lowercase letters. You can also prevent users from choosing a password that matches their first name, last name, email, or username.

## Remote User login options

Use **Enable Login with Remote User Header** when an upstream web server or identity-aware proxy authenticates users and passes a trusted server-side identity to Snipe-IT. Leave **Custom user name header** blank to use `REMOTE_USER`. The upstream identity must resolve to an active Snipe-IT username. Use a server-side variable set by your trusted upstream, and restrict access to the application server to the intended authentication path.

Use **Custom logout URL** to redirect users to the upstream sign-out page if your provider requires it. Test remote-user sign-in and sign-out before enabling **Disable other authentication mechanisms**.

## Login Attempts

Open **Admin > Login Attempts** to review recorded sign-in activity. The table shows the username, time of the attempt, user agent, IP address, and whether it succeeded. Select a column heading to change the sort order.
