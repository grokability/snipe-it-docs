---
title: Importing Licenses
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

<Image align="center" src="https://files.readme.io/db9b02372702ddc50708b9d4287983ad1e77bcbbba42863305e8fc1877628ce0-frame_generic_light-27.png" />

# Mapping License Fields

| Field             | Required | Notes                                                                                            |
| :---------------- | :------- | :----------------------------------------------------------------------------------------------- |
| Item Name         | Yes      |                                                                                                  |
| Category          | Yes      |                                                                                                  |
| Seats             | Yes      |                                                                                                  |
| Serial Number     | No       | Number of seats for the license                                                                  |
| Manufacturer      | No       |                                                                                                  |
| Supplier          | No       |                                                                                                  |
| Company           | No       |                                                                                                  |
| Purchase Date     | No       |                                                                                                  |
| Purchase Cost     | No       |                                                                                                  |
| Expiration Date   | No       | Date the license expires, if it has one. If a value is given, it must be in `YYYY-MM-DD` format. |
| Maintained        | No       |                                                                                                  |
| Reassignable      | No       |                                                                                                  |
| Order Number      | No       |                                                                                                  |
| Purchase Order    | No       |                                                                                                  |
| Notes             | No       |                                                                                                  |
| Licensed to Name  | No       | If the license has a name associated with it for licensing purposes, enter it here.              |
| Licensed to Email | No       | If the license has an email address associated with it for licensing purposes, enter it here.    |

<br />