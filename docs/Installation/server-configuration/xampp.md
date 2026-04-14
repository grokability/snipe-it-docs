---
title: XAMPP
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
[block:callout]
{
  "type": "danger",
  "body": "In general, we do not recommend using XAMPP for Snipe-IT, as there is a built-in alias for `/licenses` that you'll have to override, which can be a bit of a pain. We recommend WAMP or IIS instead if you're running on Windows, but we provide these instructions in case WAMP is not an option.",
  "title": "Note:"
}
[/block]

[block:api-header]
{
  "title": "Download Snipe-IT"
}
[/block]
Download the Snipe-IT project using one of the methods [on the Download page](/docs/downloading). We strongly recommend installing via Git. 
[block:api-header]
{
  "title": "Configure your .env"
}
[/block]
Follow the directions in the [configuration section of the normal setup](/docs/configuration).
[block:api-header]
{
  "title": "Install Xampp"
}
[/block]
Download XAMPP [from the official site](https://www.apachefriends.org/).
[block:api-header]
{
  "title": "Install Composer"
}
[/block]
In order to install required library dependencies, you'll need to install Composer. You can download Composer from [the official source here](https://getcomposer.org/download/).

After Composer is installed, open a Windows terminal and type `composer` to execute commands:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/b87962c-composer.png",
        "composer.png",
        901,
        432,
        "#292c28"
      ]
    }
  ]
}
[/block]
Use the following command from the Snipe-IT project root to install the required dependencies:
[block:code]
{
  "codes": [
    {
      "code": "composer install --no-dev --prefer-source",
      "language": "text"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Xampp Virtual Host"
}
[/block]
For the purposes of this example, we will configure the domain `snipe-it.local`.

We need to edit `httpd-vhosts.conf` that is located in `C:\xampp\apache\conf\extra\httpd-vhosts.conf` and add following lines at the end of the file:
[block:code]
{
  "codes": [
    {
      "code": "# VirtualHost for SNIPE-IT.LOCAL\n\n<VirtualHost snipe-it.local:80>\n  DocumentRoot \"C:\\xampp\\htdocs\\snipe-it\\public\"\n  ServerAdmin snipe-it.local\n  <Directory \"C:\\xampp\\htdocs\\snipe-it\">\n        Options Indexes FollowSymLinks\n        AllowOverride All\n        Require all granted\n  </Directory>\n  \n    #\n    # ScriptAlias: This controls which directories contain server scripts. \n    # ScriptAliases are essentially the same as Aliases, except that\n    # documents in the target directory are treated as applications and\n    # run by the server when requested rather than as documents sent to the\n    # client.  The same rules about trailing \"/\" apply to ScriptAlias\n    # directives as to Alias.\n    #\n    # We have to use this script alias for Snipe-IT because \n    # XAMPP has a built-in URL for /licenses.\n    # See https://github.com/snipe/snipe-it/issues/4031 for more info\n    ScriptAlias /licenses/ \"C:\\xampp\\htdocs\\snipe-it\\public\"\n    \n</VirtualHost>",
      "language": "http"
    }
  ]
}
[/block]
After this, our apache is listening to `snipe-it.local` connections, but we have to configure our hosts file that allows to redirect `snipe-it.local` to the localhost that is located in `C:\Windows\System32\drivers\etc`.

Edit your hosts file, adding our localhost for `snipe-it.local`:
[block:code]
{
  "codes": [
    {
      "code": "# localhost name resolution is handled within DNS itself.\n#\t127.0.0.1       localhost\n#\t::1             localhost\n127.0.0.1\tsnipe-it.local",
      "language": "text"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Remove Built-In Aliases"
}
[/block]
As we mentioned at the top of the page, XAMPP comes with a "built-in" URL of `/licenses`, so in order for the licenses page to load, you'll need to remove that built-in configuration. If you don't perform this next step, you'll get something like this when you click on the licenses section of Snipe-IT.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c20e897-33716331-326156aa-db6f-11e7-81a0-d966f44a2dd7.png",
        "33716331-326156aa-db6f-11e7-81a0-d966f44a2dd7.png",
        1303,
        631,
        "#07187e"
      ]
    }
  ]
}
[/block]
To remove this built-in XAMPP alias, edit your `httpd-xampp.conf` in your XAMPP config and delete lines below:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/2cdfd03-GZZvLzv.png",
        "GZZvLzv.png",
        1268,
        980,
        "#e3e3e4"
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Start Apache and MySQL"
}
[/block]
In your XAMPP interface, start Apache and MySQL:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/07b1442-xampp.png",
        "xampp.png",
        601,
        115,
        "#eff1ee"
      ]
    }
  ]
}
[/block]
Now when you go to `snipe-it.local` in your browser, it should lead you to the setup.

Note: screenshots via [Codementor](https://www.codementor.io/magarrent/how-to-install-laravel-5-xampp-windows-du107u9ji).