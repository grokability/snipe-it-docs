---
title: Subdirectories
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
Snipe-IT ***really*** wants to be run as a subdomain or on its own domain name. If you wish to run Snipe-IT in a subdirectory (`https://yourserver.com/snipe-it`) instead of at a primary domain (`http://yourserver.com`) or a sub-domain (`https://snipe-it.yourserver.com`), you'll need to go through the standard install steps 1-5, and then make a few small changes to your server configuration and `.htaccess` file.
[block:api-header]
{
  "type": "basic",
  "title": "Add an Alias Directive"
}
[/block]
In a standard Apache virtualhost setup, you'll need to add an `Alias` attribute to the virtualhost in your `httpd.conf`. That might look something like this, if your path to the Snipe-IT files were `/var/www/html/snipe-it/public`:
[block:code]
{
  "codes": [
    {
      "code": "<VirtualHost *:80>\n\n    Alias /snipe-it \"/var/www/html/snipe-it/public\"\n\n\t<Directory /var/www/html/snipe-it/public>\n\t\tAllow From All\n\t\tAllowOverride All\n\t\tOptions +Indexes\n\t</Directory>\n\n\tDocumentRoot /var/www/html/snipe-it/public\n\tServerName www.yourserver.com\n\t# Other directives here\n</VirtualHost>",
      "language": "c",
      "name": "httpd.conf"
    }
  ]
}
[/block]
(Make sure to restart the webserver after making configuration changes to the Apache configs.)
[block:api-header]
{
  "type": "basic",
  "title": "Modify Your .htaccess"
}
[/block]
You'll need to add one line to your `snipe-it/public/.htaccess` file to make this work. Immediately beneath the `RewriteEngine On`, add the option `RewriteBase /snipe-it`, once again assuming that your subdirectory URL is  `http://yourserver.com/snipe-it`.
[block:code]
{
  "codes": [
    {
      "code": "<IfModule mod_rewrite.c>\n    <IfModule mod_negotiation.c>\n        Options -MultiViews\n    </IfModule>\n\n    RewriteEngine On\n    RewriteBase /snipe-it\n\n    # Uncomment these two lines to force SSL redirect\n    # RewriteCond %{HTTPS} off\n\t  # RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]\n\n    # Redirect Trailing Slashes...\n    RewriteRule ^(.*)/$ /$1 [L,R=301]\n\n    # Handle Front Controller...\n    RewriteCond %{REQUEST_FILENAME} !-d\n    RewriteCond %{REQUEST_FILENAME} !-f\n    RewriteRule ^ index.php [L]\n</IfModule>",
      "language": "c",
      "name": ".htaccess"
    }
  ]
}
[/block]