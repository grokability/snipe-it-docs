---
title: Introduction
excerpt: Snipe-IT is a Free Open Source (FOSS) project built on Laravel 5.4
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
      slug: requirements
      title: Requirements
---
Snipe-IT was made for IT asset management, to enable IT departments to track who has which laptop, when it was purchased, which software licenses and accessories are available, and so on.

This project is  actively developed and we [release quite frequently](https://github.com/snipe/snipe-it/releases). __Check out the [Snipe-IT website](https://snipeitapp.com) for a [demo](https://snipeitapp.com/demo), a comprehensive list of features, screenshots and [our announcements](blog)  for updates on new versions.__
[block:callout]
{
  "type": "info",
  "title": "This is web-based software",
  "body": "This means that there is no executable file (aka no .exe files), and it must be run on a web server and accessed through a web browser. It runs on any flavor of Linux or OSX as well as Windows, however you are expected to have a decent working knowledge of setting up a web server on a LAMP (or equivalent IIS) stack."
}
[/block]

[block:api-header]
{
  "title": "File Structure"
}
[/block]
Since Snipe-IT is built on [Laravel](http://laravel.com), it follows a standard Laravel MVC file structure. Within the Snipe-IT project, you'll see a `public` directory. That directory should be set as your document root.
[block:callout]
{
  "type": "info",
  "body": "For all command-line commands mentioned in this documentation, you should ALWAYS be running those commands from the **Snipe-IT project directory**.",
  "title": "IMPORTANT"
}
[/block]