---
title: CSS and Javascript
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
Snipe-IT uses [Laravel Mix](https://laravel.com/docs/5.4/mix) to compile assets. The source assets are located in `resources/assets`, and can be compiled by running 
[block:code]
{
  "codes": [
    {
      "code": "// Run all Mix tasks...\nnpm run dev",
      "language": "text"
    }
  ]
}
[/block]
... from your Snipe-IT project root.

Or for production:
[block:code]
{
  "codes": [
    {
      "code": "// Run all Mix tasks and minify output...\nnpm run production",
      "language": "text"
    }
  ]
}
[/block]