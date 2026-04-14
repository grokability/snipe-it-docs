---
title: Overview
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
---
As mentioned, Snipe-IT is web-based software, which means it requires a web server to run.

You must complete all of the steps in the installation section, in addition to configuring your server. That means you will [download the software](../downloading.html), [customize your configuration files](../configuration.html), [install the dependencies with composer](../composer.html), and run the [command line utility](../command-line.html), in addition to configuring your web server.

Installation should take around twenty minutes or less, if nothing goes wrong, and if you're pretty familiar with web server configuration.

> ❗️ NOTE:
>
> You should never run Snipe-IT (or any website, ever) as a root (Linux) or Administrator (Windows). Create an unprivileged user and make them the owner of the files

<HTMLBlock>{`
<div class="grey-alert" style="padding-right: 15px;">
        <div style="float: left; padding-right: 10px">
            <a href="windows.html" style="color: black"><i class="fa fa-windows fa-2x"></i></a>
        </div>
        <div style="float: left; vertical-align: middle;">
        <strong>
            <a href="windows.html" style="color: black;">Windows 2008 R2 With IIS Configuration</a>
        </strong>
    </div>
    <div class="clear"></div>
</div>

<div class="grey-alert">
        <div style="float: left; padding-right: 10px">
            <a href="linux-osx.html" style="color: black"><i class="fa fa-linux fa-2x"></i></a>
        </div>
        <div style="float: left; vertical-align: middle;">
        <strong>
            <a href="linux-osx.html" style="color: black;">Linux / OSX Server Configuration</a>
        </strong>
    </div>
    <div class="clear" style="clear:both;"></div>
</div>
`}</HTMLBlock>

We also provide server configuration instructions for [XAMPP](xampp.html), [WAMP](wamp.html) and [Docker](docker.html).

If this all looks too overwhelming for you, we do offer [affordable hosted solutions](http://snipeitapp.com/hosting/) for folks who want to use Snipe-IT but don't know how to run a web server, or don't have time to keep up with updates.
