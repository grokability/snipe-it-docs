---
title: CSS and Javascript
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
Snipe-IT uses [Laravel Mix](https://laravel.com/docs/5.4/mix) to compile assets. The source assets are located in `resources/assets`, and can be compiled by running:

<Terminal>
  {`
    # Run all mix tasks 
    $ npm run dev

    `}
</Terminal>

... from your Snipe-IT project root.

Or for production:

<Terminal>
  {`
    # Run all production mix tasks 
    $ npm run prod

    `}
</Terminal>

> ❗️ Please do not commit generated assets
>
> It makes PR reviews really difficult. We'll run those after reviewing and accepting the PR.