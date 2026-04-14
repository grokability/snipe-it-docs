---
title: Install Dependencies
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: generate-your-app-key
      title: Generate Your App Key
    - type: basic
      slug: installation-issues
      title: Installation/Upgrading Issues
    - type: basic
      slug: getting-help
      title: Getting Help
---
Composer is a package manager for PHP that allows us to manage the dependencies for the various vendor packages we utilize in Snipe-IT. Vendor packages are PHP libraries that someone else wrote, and that we use in Snipe-IT to help make it awesome.

These are not the same thing as the [system requirements](doc:requirements), which are technologies that the server itself needs in order to run Snipe-IT (such as a database, etc).

For this next step, you'll need an SSH client (such as Terminal.app for Mac or Putty or MobaXterm for Windows).
[block:callout]
{
  "type": "danger",
  "body": "Never run composer as a super-user or Administrator. Always run it as the user that owns the Snipe-IT files. Running composer as a super-user will break things in ways that will be difficult to debug later. Just don't do it",
  "title": "IMPORTANT:"
}
[/block]
# <i class="fa fa-linux"></i> Linux / OSX

It is not required to install composer globally, however if you wish to, you can find instructions on how to do so on [the Composer website](https://getcomposer.org/).


[block:code]
{
  "codes": [
    {
      "code": "cd <install-dir>\ncurl -sS https://getcomposer.org/installer | php\nphp composer.phar install --no-dev --prefer-source",
      "language": "shell",
      "name": "ssh "
    }
  ]
}
[/block]

### For global composer installations
[block:code]
{
  "codes": [
    {
      "code": "cd <install-dir>\ncomposer install --no-dev --prefer-source",
      "language": "text",
      "name": "ssh"
    }
  ]
}
[/block]

# <i class="fa fa-windows"></i> Windows

- [Download Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe) from the Composer website.
- Move the `Composer-Setup.exe` file to `C:\inetpub\wwwroot\snipe-it`
- Open `C:\inetpub\wwwroot\snipe-it` in Windows Explorer
- Double-Click on Composer-Setup.exe to install it
- Open up a cmd window and run 'cd C:\inetpub\wwwroot\snipe-it'
- Type 'composer install' and run it. This will install the dependencies.