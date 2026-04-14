---
title: Importing Manufacturers
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: importing
      title: Importing
      type: basic
    - slug: importer-issues
      title: Importer Issues
      type: basic
---
While importing other things like assets, accessories, licenses, etc, manufacturers will  be created for you if they don't exist, sometimes you may want to import a large number of manufacturers at one time before you begin adding other things.

You can **[find a sample CSV to start from in the source on Github](https://github.com/grokability/snipe-it/tree/master/sample_csvs)**.

<Image align="center" src="https://files.readme.io/1c238a429dcec00d9154728e506ebcb3710a81ef64a1cb4903acb47b1b28f67d-frame_generic_light-24.png" />

# Mapping Manufacturer Fields

| Field               | Example                                              | Required | Notes                                                                                                                                                  |
| :------------------ | :--------------------------------------------------- | :------- | :----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                | `Apple, Inc`                                         | Yes      |                                                                                                                                                        |
| Notes               |                                                      | No       |                                                                                                                                                        |
| Support Phone       | `https://support.apple.com`                          | No       |                                                                                                                                                        |
| Support Email       |                                                      | No       |                                                                                                                                                        |
| URL                 | `https://apple.com`                                  | No       |                                                                                                                                                        |
| Warranty Lookup URL | `https://checkcoverage.apple.com/{LOCALE}/{SERIAL}.` | No       | Variables `{LOCALE}`, `{SERIAL}`, `{MODEL_NUMBER}`, and `{MODEL_NAME}` may be used in your URL to have those values auto-populate when viewing assets. |

<br />
