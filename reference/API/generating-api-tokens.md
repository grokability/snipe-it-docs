---
title: Generating API Tokens
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
In order to use the API, you'll need to generate an API key that will be associated with your user. You can do this through the Snipe-IT web interface, by going to your account dropdown in the top right and clicking on "Manage API Keys".

![758](https://files.readme.io/5b46d57-Screen_Shot_2017-12-12_at_12.12.32_AM.png "Screen Shot 2017-12-12 at 12.12.32 AM.png")

Alternatively, you can generate a personal access token API key via the command line by running:

```shell
php artisan passport:client --personal
```
