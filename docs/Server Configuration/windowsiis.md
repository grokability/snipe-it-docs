---
title: Windows/IIS
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
---
[block:api-header]
{
  "type": "basic",
  "title": "Setting Up an IIS Website"
}
[/block]

[block:callout]
{
  "type": "info",
  "title": "NOTE:",
  "body": "For the purposes of this walkthrough, we are assuming you're using `assets.portal.local` as your Snipe-IT local domain name. This should be changed for your own installation."
}
[/block]
- Extract Snipe-IT to `C:\inetpub\wwwroot\snipe-it` (folder name can be changed but we will reference it as is shown here)
- Run IIS Manager
- Right Click `Sites` and `Add Website` (See settings below)
- Click `OK`
[block:code]
{
  "codes": [
    {
      "code": "Site name: Snipe IT\nPhysical path: C:\\inetpub\\wwwroot\\snipe-it\\public\nBinding\nType: http\nIP address: All Unassigned or a specific IP if you have one you will be using\nPort: 80 or any you wish to use\nHost name: assets.portal.local ",
      "language": "http",
      "name": "Website Settings"
    }
  ]
}
[/block]
Your site will now appear in the list.
[block:api-header]
{
  "type": "basic",
  "title": "Fix Permissions"
}
[/block]
**Add permissions for the IIS user for the `uploads` folder:**

- Go to `C:\inetpub\wwwroot\snipe-it\public`
- Right Click `uploads` <i class="fa fa-arrow-right"></i> Properties
- Go to the Security Tab <i class="fa fa-arrow-right"></i> Edit
- Click Add and change location to local machine
- Type IUSR in object name box
- Click OK
- Give IUSR *full control* permissions
- Click OK twice


**Add permissions for the IIS user for the `cache` folder:**

- Go to `C:\inetpub\wwwroot\snipe-it\bootstrap`
- Right Click `cache` <i class="fa fa-arrow-right"></i> Properties
- Go to the Security Tab <i class="fa fa-arrow-right"></i> Edit
- Click Add and change location to local machine
- Type IUSR in object name box
- Click OK
- Give IUSR *full control* permissions
- Click OK twice


**Add permissions for the IIS user for the `storage` folder:**

- Go to `C:\inetpub\wwwroot\snipe-it\`
- Right Click `storage` <i class="fa fa-arrow-right"></i> Properties
- Go to the Security Tab <i class="fa fa-arrow-right"></i> Edit
- Click Add and change location to local machine
- Type IUSR in object name box
- Click OK
- Give IUSR *modify* permissions
- Click OK twice


**Add permissions for the IIS user for the `Windows Temp` folder:**

- Go to `C:\Windows\`
- Right Click `temp` <i class="fa fa-arrow-right"></i> Properties
- Go to the Security Tab <i class="fa fa-arrow-right"></i> Edit
- Click Add and change location to local machine
- Type IUSR in object name box
- Click OK
- Give IUSR *modify* permissions
- Click OK twice
[block:callout]
{
  "type": "info",
  "title": "NOTE:",
  "body": "Previous versions of Snipe-IT on IIS required you to import the .htaccess file to create the rewrite rules, however v3.0 and higher include a web.config file that handles those rules for you, so that step is no longer necessary."
}
[/block]
Much <i class="fa fa-heart heart" style="color:red"></i> to [@madd15](http://github.com/madd15) for writing up the Windows installation guide!