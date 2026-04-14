---
title: Windows/IIS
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
  "title": "Enable Additional HTTP verbs for api and frontend usage"
}
[/block]
IIS may not enable the DELETE, PUT, or PATCH verb by default.  The following steps are necessary:
See <a href="https://github.com/snipe/snipe-it/issues/5034#issuecomment-372442220">#5034</a> for further details
- Enter IIS Manager
- Select your site.
- Open "Handler Mappings"
- Select PHP mappings (there may be more than one) and open it.
- Click on "Request Restrictions" and select the "Verbs" Tab
-  Add DELETE,PUT,PATCH to the list of verbs so that it reads "GET,HEAD,POST,DELETE,PUT,PATCH"
- Save the changes.
- Do this for all php mappings listed.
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
- Give IUSR *full control*
- Click OK twice


**Add permissions for the IIS user for the `cache` folder:**

- Go to `C:\inetpub\wwwroot\snipe-it\bootstrap`
- Right Click `cache` <i class="fa fa-arrow-right"></i> Properties
- Go to the Security Tab <i class="fa fa-arrow-right"></i> Edit
- Click Add and change location to local machine
- Type IUSR in object name box
- Click OK
- Give IUSR *full control*
- Click OK twice


**Add permissions for the IIS user for the `storage` folder:**

- Go to `C:\inetpub\wwwroot\snipe-it\`
- Right Click `storage` <i class="fa fa-arrow-right"></i> Properties
- Goto Security Tab <i class="fa fa-arrow-right"></i> Edit
- Click Add and change location to local machine
- Type IUSR in object name box
- Click OK
- Give IUSR modify permissions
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

[block:api-header]
{
  "title": "Set Additional Handler Mappings"
}
[/block]
Since Snipe-IT consumes its own API in some cases, you'll need to add additional Handler Mappings for some lesser-known HTTP verbs. 

- Enter IIS Manager
- Select your site
- Open `Handler Mappings`
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/ba009f5-37789697-00d6eadc-2ddb-11e8-9893-8a84f5288f31.png",
        "37789697-00d6eadc-2ddb-11e8-9893-8a84f5288f31.png",
        987,
        194,
        "#e3e3e4"
      ],
      "caption": ""
    }
  ]
}
[/block]
Select a PHP mapping (there may be more than one) and open it:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/d3eade0-37789749-1812e19c-2ddb-11e8-8e94-a92a167390c3.png",
        "37789749-1812e19c-2ddb-11e8-8e94-a92a167390c3.png",
        496,
        193,
        "#e8eaeb"
      ]
    }
  ]
}
[/block]
Click on `Request Restrictions`
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/da5e58c-37789726-0ba28732-2ddb-11e8-8c6c-2779c8448b8a.png",
        "37789726-0ba28732-2ddb-11e8-8c6c-2779c8448b8a.png",
        469,
        417,
        "#e6e6e8"
      ]
    }
  ]
}
[/block]
- Select the `Verbs` Tab
- Add `DELETE,PUT,PATCH` to the list of verbs so that it reads `GET,HEAD,POST,DELETE,PUT,PATCH`
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/986ddb7-37789736-0ff718e8-2ddb-11e8-8782-679564a00e3f.png",
        "37789736-0ff718e8-2ddb-11e8-8782-679564a00e3f.png",
        469,
        390,
        "#e7e7e7"
      ]
    }
  ]
}
[/block]
Save the changes.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/d6fe27f-37789739-146af016-2ddb-11e8-9953-6f3a6856a6f6.png",
        "37789739-146af016-2ddb-11e8-9953-6f3a6856a6f6.png",
        469,
        412,
        "#e8e7e8"
      ]
    }
  ]
}
[/block]
If you receive this error...
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/e52de80-37789749-1812e19c-2ddb-11e8-8e94-a92a167390c3.png",
        "37789749-1812e19c-2ddb-11e8-8e94-a92a167390c3.png",
        496,
        193,
        "#e8eaeb"
      ]
    }
  ]
}
[/block]
... then add double quotes around the Executable (optional): field
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/7ecd7ba-37789761-1c49d6c6-2ddb-11e8-89f3-6755a9852fe6.png",
        "37789761-1c49d6c6-2ddb-11e8-89f3-6755a9852fe6.png",
        474,
        418,
        "#e5e4e6"
      ]
    }
  ]
}
[/block]
Click Yes for Fast-CGI message:

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/6bc337b-37789773-20a8f49a-2ddb-11e8-9ad0-13e2ba3c381d.png",
        "37789773-20a8f49a-2ddb-11e8-9ad0-13e2ba3c381d.png",
        482,
        191,
        "#e6e6e8"
      ]
    }
  ]
}
[/block]
Repeat for all remaining php mappings listed.

Much <i class="fa fa-heart heart" style="color:red"></i> to [@madd15](https://github.com/madd15) for writing up the original Windows installation guide, and to [@colinerd](https://github.com/colinerd) for the screenshots and documentation on the Handler Mappings.