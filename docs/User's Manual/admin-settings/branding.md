---
title: Branding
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
      slug: general-settings
      title: General Settings
---
Snipe-IT comes with several options for changing the logo and colors for your Snipe-IT installation. Simply click on the Branding section in the Admin panel in the top right navigation menu.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/b5f9af8-Admin____Snipe-IT_Demo.png",
        "Admin____Snipe-IT_Demo.png",
        1097,
        609,
        "#e6edef"
      ]
    }
  ]
}
[/block]
That will open the Branding interface, where you can change the name of your app, upload a logo, select a branding style (logo, text, or both), and select whether or not you want the emails that Snipe-IT generates to link back to your installation. (Disabling this can be helpful if the majority of your users don't interact with the app.)
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/7639a09-Screen_Shot_2017-11-15_at_2.35.30_PM.png",
        "Screen Shot 2017-11-15 at 2.35.30 PM.png",
        1404,
        1422,
        "#297364"
      ]
    }
  ]
}
[/block]
You'll also see a color picker tool that will allow you to select a header color from a palette, but if you know the hex code for the color you want, you may enter that directly as well.
[block:api-header]
{
  "title": "Custom CSS"
}
[/block]
Snipe-IT also allows you much greater color customizations if you know a little CSS, by using the Custom CSS field.

In this text box, enter the CSS overrides you would like to use, ***without*** the `<style></style>` tags. 

For example, the following custom CSS:
[block:code]
{
  "codes": [
    {
      "code": ".skin-blue .sidebar-menu>li.active>a, .skin-blue .sidebar-menu>li:hover>a {\n   background-color: red; \n}",
      "language": "css"
    }
  ]
}
[/block]
would modify the hover state of the sidenav, like this:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/080d090-Screen_Shot_2017-11-15_at_2.35.08_PM.png",
        "Screen Shot 2017-11-15 at 2.35.08 PM.png",
        2268,
        1064,
        "#356989"
      ]
    }
  ]
}
[/block]