---
title: Importing Accessories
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
You can **[find a sample CSV to start from in the source on Github](https://github.com/grokability/snipe-it/tree/master/sample_csvs)**.

<Image align="center" src="https://files.readme.io/20a0321d8666a8d9f2109f5703d837db68dc7e4ab940ec6c44842dce50d81185-frame_generic_light-26.png" />

# Mapping Accessory Fields

| Field         | Required | Notes                                                                                        |
| :------------ | :------- | :------------------------------------------------------------------------------------------- |
| Name          | Yes      |                                                                                              |
| QTY           | Yes      | Quantity of individual accessories of this type.                                             |
| Category      | Yes      | Name of the category the accessory belongs in. This will be created if it does not exist.    |
| Company       | No       | Name of the company the accessory belongs to.                                                |
| Supplier      | No       | Name of the supplier for the accessory. This will be created if it does not exist.           |
| Manufacturer  | No       | Name of the manufacturer for the accessory. This will be created if it does not exist.       |
| Location      | No       | Name of the location the accessory belongs to.                                               |
| Min Amount    | No       | Minimum number of this accessory that should be in stock before triggering inventory alerts. |
| Model Number  | No       | Model number of this accessory.                                                              |
| Notes         | No       |                                                                                              |
| Purchase Date | No       |                                                                                              |
| Purchase Cost | No       |                                                                                              |

<br />