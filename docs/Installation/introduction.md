---
title: Introduction
excerpt: Snipe-IT is a Free Open Source (FOSS) project built on Laravel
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
Snipe-IT was made for IT asset management, to enable IT departments to track who has which laptop, when it was purchased, which software licenses and accessories are available, and so on - although we've definitely seen folks using for non-IT asset tracking as well. Oil rigs, theater equipment, even human body parts! (We didn't ask too many questions about that last one.)

<Image align="center" border={false} src="https://files.readme.io/a2414c5fa4b1974a91ea492235c6fd72fcc17865d55e277a162f96ae09973a6b-frame_generic_light.png" />

This project is  actively developed and we [release quite frequently](https://github.com/snipe/snipe-it/releases). **Check out the [Snipe-IT website](https://snipeitapp.com) for a [demo](https://snipeitapp.com/demo), a comprehensive [list of features](https://snipeitapp.com/product), screenshots and [our announcements](https://grokstar.dev/)  for updates on new versions.**

> 📘 This is web-based software
>
> This means that there is no executable file (aka no `.exe` files), and it must be run on a web server and accessed through a web browser. It runs on any flavor of Linux or OSX as well as Windows, **however you are expected to have a decent working knowledge of setting up a web server** on a LAMP (or equivalent IIS) stack.

## File Structure

Since Snipe-IT is built on [Laravel](http://laravel.com), it follows a standard Laravel MVC file structure. Within the Snipe-IT project, you'll see a `public` directory. That directory should be set as your document root.

> 📘 IMPORTANT
>
> For all command-line commands mentioned in this documentation, you should ALWAYS be running those commands from the **Snipe-IT project directory**.
