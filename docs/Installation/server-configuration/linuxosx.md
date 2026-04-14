---
title: Linux/OSX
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
Setting up a web server can sound daunting for folks who don't normally do that kind of thing. This guide will help you walk through the configuration for Apache or Nginx on Linux and OSX.
[block:api-header]
{
  "type": "basic",
  "title": "Using Apache"
}
[/block]
The most common setup for Snipe-IT on a linux server is to use Apache, so if you're not sure what to pick, Apache might be the best bet, as it's free, easy to configure, and well documented.
[block:callout]
{
  "type": "danger",
  "body": "The `DocumentRoot` in your server configuration must be set to the `public` directory that ships with Snipe-IT.",
  "title": "IMPORTANT:"
}
[/block]
In a standard Apache virtualhost setup, that might look something like this:
[block:code]
{
  "codes": [
    {
      "code": "<VirtualHost *:80>\n\t<Directory /var/www/html/public>\n\t\tAllow From All\n\t\tAllowOverride All\n\t\tOptions -Indexes\n\t</Directory>\n\n\tDocumentRoot /var/www/html/public\n\tServerName www.yourserver.com\n\t# Other directives here\n</VirtualHost>",
      "language": "c",
      "name": "Virtualhost in Linux Apache"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "`/var/www/html/public` is a common path used on web servers, however you will want to change `/var/www/html/public` to wherever the `public` directory is in within the Snipe-IT files on your server. If you are using the installer script for Centos6+/Ubuntu 14+ remember to change your `Directory` and `DocumentRoot` to `/var/www/html/snipeit/public`.",
  "title": "NOTE:"
}
[/block]
Snipe-IT uses a .htaccess file to include some rewrite rules to handle URLs. If you prefer to include those rules in your web server configuration instead of using the .htaccess (for whatever reason, performance, security...), your configuration would look something like this:

[block:code]
{
  "codes": [
    {
      "code": "<VirtualHost *:80>\n\t<Directory /var/www/html/public>\n\t\tAllow From All\n\t\tAllowOverride None\n\t\tOptions None\n\t</Directory>\n\n\tDocumentRoot /var/www/html/public\n\tServerName www.yourserver.com\n\t# Other directives here\n\n\tRewriteEngine On\n\t# From public/.htaccess\n\tRewriteCond %{DOCUMENT_ROOT}%{REQUEST_FILENAME} !-d\n\tRewriteCond %{REQUEST_URI} (.+)/$\n\tRewriteRule ^ %1 [L,R=301]\n\tRewriteCond %{DOCUMENT_ROOT}%{REQUEST_FILENAME} !-d\n\tRewriteCond %{DOCUMENT_ROOT}%{REQUEST_FILENAME} !-f\n\tRewriteRule ^ /index.php [L]\n</VirtualHost>",
      "language": "text"
    }
  ]
}
[/block]
An OS X virtualhost setup could look more like:
[block:code]
{
  "codes": [
    {
      "code": "<Directory \"/Users/youruser/Sites/snipe-it/public/\">\n\tAllow From All\n\tAllowOverride All\n\tOptions -Indexes\n</Directory>\n\n<VirtualHost *:80>\n\tServerName \"www.yourserver.com\"\n\tDocumentRoot \"/Users/youruser/Sites/snipe-it/public\"\n</VirtualHost>",
      "language": "c",
      "name": "Virtualhost in OSX"
    }
  ]
}
[/block]
Snipe-IT requires `mod_rewrite` to be installed and enabled on systems running Apache. For more information on how to set up `mod_rewrite`, [click here](http://xmodulo.com/2013/01/how-to-enable-mod_rewrite-in-apache2-on-debian-ubuntu.html).
[block:callout]
{
  "type": "info",
  "title": "NOTE:",
  "body": "In Apache 2.4, you may need to use `Require all granted` instead of `Allow From All`"
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Using Nginx and PHP-FPM"
}
[/block]
If you wish to use Nginx and PHP-FPM instead of Apache, PHP-FPM will need to be installed and setup to listen on a socket.  For more information on how to setup PHP-FPM, [click here](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-12-04#step-five—configure-php).

[block:code]
{
  "codes": [
    {
      "code": "server {\n    listen 80;\n    server_name localhost;\n\n    root /Users/youruser/Sites/snipe-it/public/;\n    index index.php index.html index.htm;\n\n    location / {\n        try_files $uri $uri/ /index.php$is_args$args;\n    }\n\n    location ~ \\.php$ {\n        try_files $uri $uri/ =404;\n        fastcgi_pass unix:/var/run/php5-fpm-www.sock;\n        fastcgi_index index.php;\n        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;\n        include fastcgi_params;\n    }\n}",
      "language": "c"
    }
  ]
}
[/block]
If you prefer to use a forced SSL setup, you can use the following configuration instead.
[block:code]
{
  "codes": [
    {
      "code": "server {\n    listen 80;\n    server_name localhost;\n\n    return 301 https://$server_name$request_uri;\n}\n\nserver {\n    listen 443 ssl;\n    server_name localhost;\n\n    ssl_certificate /path/to/your.crt;\n    ssl_certificate_key /path/to/your.key;\n    ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;\n    ssl_prefer_server_ciphers on;\n    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-RC4-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA:RC4-SHA:!aNULL:!eNULL:!EXPORT:!DES:!3DES:!MD5:!DSS:!PKS;\n    ssl_session_timeout 5m;\n    ssl_session_cache builtin:1000 shared:SSL:10m;\n\n    root /Users/youruser/Sites/snipe-it/public/;\n    index index.php index.html index.htm;\n\n    location / {\n        try_files $uri $uri/ /index.php$is_args$args;\n    }\n\n    location ~ \\.php$ {\n        try_files $uri $uri/ =404;\n        fastcgi_pass unix:/var/run/php5-fpm-www.sock;\n        fastcgi_index index.php;\n        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;\n        include fastcgi_params;\n    }\n}",
      "language": "c",
      "name": "Nginx Forced SSL"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "info",
  "title": "NOTE:",
  "body": "With the SSL configuration you will need to adjust the path to your SSL certificate or it will not work.  You can use a proper certificate generated from a CA or a self-signed certificate.  For more information on creating a self-signed certificate, [click here](https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-nginx-for-ubuntu-12-04)."
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Running Snipe-IT on an EC2 Micro Instance"
}
[/block]
Depending on your needs, you could probably run this system in an EC2 micro instance. It doesn't take up very much memory and typically won't be a super-high-traffic application. EC2 micros fall into the free/dirt-cheap tier, which might make this a nice option. One thing to note though - composer can be a little memory-intensive while you're running updates, and you may have trouble with it failing on a micro. You can crank the` memory_limit` up in `php.ini`, but EC2 micros have swap disabled by default, so even that may not cut it. If you run into totally unhelpful error messages while running composer updates (like simply 'Killed') or fatal memory issues mentioning phar, your best bet will be to enable swap:
[block:code]
{
  "codes": [
    {
      "code": "sudo /bin/dd if=/dev/zero of=/var/swap.1 bs=1M count=1024\nsudo /sbin/mkswap /var/swap.1\nsudo /sbin/swapon /var/swap.1",
      "language": "shell",
      "name": "(via command line)"
    }
  ]
}
[/block]
If you need more than 1024MB then change that to something higher.

To enable it by default after reboot, add this line to /etc/fstab:
[block:code]
{
  "codes": [
    {
      "code": "/var/swap.1 swap swap defaults 0 0",
      "language": "shell",
      "name": "/etc/fstab"
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Notes on SELinux"
}
[/block]
If you’re running SELinux, you’ll need to change the security context in order for the web server to be able to write to files where needed (log files, image uploads, sessions, etc).

If you’re not sure, don’t worry about it unless you’ve set up Snipe-IT and you’re hitting permission errors even after you’ve updated the directory permissions to be writable.

To tell if you’re running SELinux, you can run:

[block:code]
{
  "codes": [
    {
      "code": "cat /etc/sysconfig/selinux",
      "language": "shell",
      "name": "(via command line)"
    }
  ]
}
[/block]
or

[block:code]
{
  "codes": [
    {
      "code": "sestatus",
      "language": "shell",
      "name": "(via command line)"
    }
  ]
}
[/block]
If it turns out you’re running SELinux, the syntax for permanently changing the security context on a directory is:

[block:code]
{
  "codes": [
    {
      "code": "semanage fcontext -a -t <type> \"<path/regex>\"",
      "language": "shell",
      "name": "(via command line)"
    }
  ]
}
[/block]
So for example, you might do something like:
[block:code]
{
  "codes": [
    {
      "code": "semanage fcontext -a -t httpd_sys_rw_content_t \"/srv/snipeit/storage(/.*)?\"\nrestorecon -RF /srv/snipeit/storage\nrestorecon -RF /var/www/html/snipeit/bootstrap/cache",
      "language": "shell",
      "name": "(via command line)"
    }
  ]
}
[/block]
Depending on where your Snipe-IT files are located. This will change the default SELinux file context for the folder and everything in it. It will then apply this "new" default context to the folder and everything in it. Note: never use chcon for anything but testing; it will not survive a filesystem relabel nor using the restorecon command.

As a last resort, you can try [disabling SELinux](http://www.cyberciti.biz/faq/howto-turn-off-selinux/), although we don't really recommend that.
[block:api-header]
{
  "title": "Send email with SELinux enabled"
}
[/block]
when sending email while selinux enabled you will probably get the following error:


[block:code]
{
  "codes": [
    {
      "code": "[2017-12-07 15:34:32] production.ERROR: Swift_TransportException: Connection could not be established with host masked_ip [Permission denied #13] in /var/www/html/snipeit/vendor/swiftmailer/swiftmailer/lib/classes/Swift/Transport/StreamBuffer.php:268",
      "language": "shell",
      "name": "tailf /var/www/html/snipeit/storage/logs/laravel-DATE.log"
    }
  ]
}
[/block]
In order to be able to send emails you need to install `policycoreutils-python` and after running `audit2allow -w -a` you will see the following:
[block:code]
{
  "codes": [
    {
      "code": "type=AVC msg=audit(1512628596.912:279): avc:  denied  { name_connect } for  pid=1607 comm=\"httpd\" dest=25 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:smtp_port_t:s0 tclass=tcp_socket\n\tWas caused by:\n\tOne of the following booleans was set incorrectly.\n\tDescription:\n\tAllow httpd to can network connect\n\n\tAllow access by executing:\n\t# setsebool -P httpd_can_network_connect 1\n\tDescription:\n\tAllow httpd to can sendmail\n\n\tAllow access by executing:\n\t# setsebool -P httpd_can_sendmail 1\n\tDescription:\n\tAllow nis to enabled\n\n\tAllow access by executing:\n\t# setsebool -P nis_enabled 1",
      "language": "shell",
      "name": "audit2allow -w -a"
    }
  ]
}
[/block]
Then, you only need to add the following and test send email again:
[block:code]
{
  "codes": [
    {
      "code": "setsebool -P httpd_can_network_connect 1\nsetsebool -P httpd_can_sendmail 1",
      "language": "shell"
    }
  ]
}
[/block]