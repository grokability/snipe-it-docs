---
title: Localization
excerpt: Set the language and time/date display of your Snipe-IT installation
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
      slug: notifications
      title: Notifications
---
## Default Language

Thanks to a wonderful group of volunteer community translators, Snipe-IT has been [translated into many different languages](#available-languages). You can set an overall application default language, and your users can also have their own language.

<Image align="center" src="https://files.readme.io/c21a4ab1ebd4e6d0bdc54d168800a06a512116287d767973ed3262c39d6a95fa-frame_generic_light-9.png" />

The default language will be used if the user has no overriding language set, and will also be used on the login and forgotten password screens, before the user is logged in and we know who they are.

You can change the default language used by Snipe-IT by selecting a different available locale from the `Admin > Localization Settings` menu.

![1606](https://files.readme.io/7911114-Screen_Shot_2016-08-16_at_2.43.09_AM.png "Screen Shot 2016-08-16 at 2.43.09 AM.png")

Additionally, you can set the language for individual users by editing their profile.

![1070](https://files.readme.io/7bf8dba-Screen_Shot_2016-08-16_at_2.44.44_AM.png "Screen Shot 2016-08-16 at 2.44.44 AM.png")

And users can change their own language by editing their own profile.

Please note that because translations are provided by volunteers from the community, they may not be 100% translated. If you're interested in helping us translate, please see the [translation documentation](https://snipe-it.readme.io/docs/translations).

## Available languages

These are the language options in the Snipe-IT 8.8.4 picker. Use the locale code if you set the default with [`APP_LOCALE`](doc:configuration#setting-a-language).

| Language              | Locale code |
| :-------------------- | :---------- |
| English (US)          | `en-US`     |
| English (UK)          | `en-GB`     |
| Amharic               | `am-ET`     |
| Afrikaans             | `af-ZA`     |
| Arabic                | `ar-SA`     |
| Armenian              | `hy-AM`     |
| Bulgarian             | `bg-BG`     |
| Chinese Simplified    | `zh-CN`     |
| Chinese Traditional   | `zh-TW`     |
| Catalan               | `ca-ES`     |
| Croatian              | `hr-HR`     |
| Czech                 | `cs-CZ`     |
| Danish                | `da-DK`     |
| Dutch                 | `nl-NL`     |
| English, Indonesia    | `en-ID`     |
| Estonian              | `et-EE`     |
| Filipino              | `fil-PH`    |
| Finnish               | `fi-FI`     |
| French                | `fr-FR`     |
| German                | `de-DE`     |
| German (Informal)     | `de-if`     |
| Greek                 | `el-GR`     |
| Hebrew                | `he-IL`     |
| Hungarian             | `hu-HU`     |
| Icelandic             | `is-IS`     |
| Indonesian            | `id-ID`     |
| Irish                 | `ga-IE`     |
| Italian               | `it-IT`     |
| Japanese              | `ja-JP`     |
| Khmer                 | `km-KH`     |
| Korean                | `ko-KR`     |
| Lithuanian            | `lt-LT`     |
| Latvian               | `lv-LV`     |
| Macedonian            | `mk-MK`     |
| Malay                 | `ms-MY`     |
| Maori                 | `mi-NZ`     |
| Mongolian             | `mn-MN`     |
| Norwegian Bokmål      | `nb-NO`     |
| Oromo (Ethiopian)     | `om-ET`     |
| Persian               | `fa-IR`     |
| Polish                | `pl-PL`     |
| Portuguese            | `pt-PT`     |
| Portuguese, Brazilian | `pt-BR`     |
| Romanian              | `ro-RO`     |
| Russian               | `ru-RU`     |
| Serbian (Latin)       | `sr-CS`     |
| Slovak                | `sk-SK`     |
| Slovenian             | `sl-SI`     |
| Somali                | `so-SO`     |
| Spanish               | `es-ES`     |
| Spanish, Colombia     | `es-CO`     |
| Spanish, Mexico       | `es-MX`     |
| Spanish, Venezuela    | `es-VE`     |
| Swedish               | `sv-SE`     |
| Tagalog               | `tl-PH`     |
| Tamil                 | `ta-IN`     |
| Thai                  | `th-TH`     |
| Turkish               | `tr-TR`     |
| Ukrainian             | `uk-UA`     |
| Vietnamese            | `vi-VN`     |
| Welsh                 | `cy-GB`     |
| Zulu                  | `zu-ZA`     |

## Name Display Format

Choose how Snipe-IT displays people's names, such as first name followed by last name or last name followed by first name.

## Time and Date Display

Use this setting to customize the way dates and times are displayed in Snipe-IT.

## Day the Week Starts On

Choose the first day of the week in date pickers.

## Default Currency

Use this setting for the default currency your organization normally uses for purchase cost. Currencies can also be overridden at the Location level, but this default will be used if no Location-specific currency is provided.

Use the number format next to the currency code to choose the thousands and decimal separators, such as `1,234.56` or `1.234,56`.
