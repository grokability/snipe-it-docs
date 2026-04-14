---
title: '- Google Two-Factor'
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
Starting in version 3.6.0, Snipe-IT now supports Google Authenticator two-factor authentication. To turn this on, simply turn it on in your Admin > Settings.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/a0ed7c5-Screen_Shot_2016-11-02_at_3.35.25_AM.png",
        "Screen Shot 2016-11-02 at 3.35.25 AM.png",
        1914,
        200,
        "#9e9ea0"
      ]
    }
  ]
}
[/block]
The three options available are:
[block:parameters]
{
  "data": {
    "h-0": "Option",
    "h-1": "Description",
    "0-0": "Disabled",
    "0-1": "Two-factor will not be enforced for any users.",
    "1-0": "Selective",
    "1-1": "Users can opt-in to enable two-factor authentication in their profile if their individual or group permissions allow it.",
    "2-0": "Required",
    "2-1": "All users must use two-factor authentication."
  },
  "cols": 2,
  "rows": 3
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Device Enrollment"
}
[/block]
The first time a user attempts to login to an account with two-factor enabled or required, they will be presented with a QR code to add the two-factor configuration to their device. They should simply be able to scan the QR code from within the Google Authenticator or Authy apps, and enter the verification code. 
[block:api-header]
{
  "type": "basic",
  "title": "Enabling/Disabling Per User"
}
[/block]
If your two-factor settings are set to "Selective", you can disable or enable two-factor on specific users by editing their settings within People > Edit User. 

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/563f09a-Screen_Shot_2016-11-02_at_3.39.19_AM.png",
        "Screen Shot 2016-11-02 at 3.39.19 AM.png",
        1654,
        328,
        "#e1e1e1"
      ]
    }
  ]
}
[/block]
If you want to prevent the user from changing this setting in their profile, make sure you disallow that permission in their user or group Permissions. 
[block:api-header]
{
  "title": "Resetting the Two-Factor Device for a User"
}
[/block]
In that same section of the user's profile, you'll see an option to reset the two-factor secret. You'll want to do this if, for example, your user's device is lost or stolen. It will clear the Google Authenticator secret and will present them with a new QR configuration the next time they login, so they can register their new device. You can find that button on the Edit User page.