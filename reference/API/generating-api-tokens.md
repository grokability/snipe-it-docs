---
title: Generating API Tokens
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
In order to use the API, you'll need to generate an API key that will be associated with your user. You can do this through the Snipe-IT web interface, by going to your account dropdown in the top right and clicking on "Manage API Keys".
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5b46d57-Screen_Shot_2017-12-12_at_12.12.32_AM.png",
        "Screen Shot 2017-12-12 at 12.12.32 AM.png",
        758,
        414,
        "#e9edef"
      ]
    }
  ]
}
[/block]
If you run into an error when trying to create API tokens through the GUI, try running:

[block:code]
{
  "codes": [
    {
      "code": "php artisan passport:install\nphp artisan passport:client --personal",
      "language": "shell"
    }
  ]
}
[/block]
If you're planning on writing custom code to interact with the API or want to just use this interactive documentation to play with our development API, read on -- or get a [quick start interacting with your API via Postman](#testing-in-postman).