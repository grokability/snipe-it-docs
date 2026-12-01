---
title: Branding
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
  pages:
    - type: basic
      slug: general-settings
      title: General Settings
---
Snipe-IT comes with several options for changing the logo and colors for your Snipe-IT installation. Simply click on the Branding section in the Admin panel in the top right navigation menu.

That will open the Branding interface, where you can change the name of your app, upload logos, select a branding style (logo, text, or both), and select whether or not you want the emails that Snipe-IT generates to link back to your installation. (Disabling this can be helpful if the majority of your users don't interact with the app.)

<Image align="center" src="https://files.readme.io/1c4ec30278b6bae189c5d43f6198ed21ad2baf94564124c21bd77983d437fac7-frame_generic_light-4.png" />

You'll also see a color picker tool that will allow you to select a header color from a palette, but if you know the hex code for the color you want, you may enter that directly as well.

## Light and dark themes

Set your instance's header color and its light and dark link colors in **Admin > Settings > Branding**. Users can switch their theme from the account menu and override link colors in **Edit Profile**. Users without a link color override inherit the instance's branding.

## Custom CSS

Snipe-IT also allows you much greater color customizations if you know a little CSS, by using the Custom CSS field.

In this text box, enter the CSS overrides you would like to use, _**without**_ the `<style></style>` tags.

For example, the following custom CSS:

```css
.skin-blue .sidebar-menu>li.active>a, .skin-blue .sidebar-menu>li:hover>a {
   background-color: red; 
}
```

would modify the hover state of the sidenav, like this:

<Image align="center" src="https://files.readme.io/9b0c6551af59d9ec6375c18a914fb946771e97eb8d0bb8fb391e766b71bb637b-frame_generic_light-5.png" />
