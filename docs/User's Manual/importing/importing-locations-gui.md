---
title: Importing Locations
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: importer-issues
      title: Importer Issues
      type: basic
    - slug: importing
      title: Importing
      type: basic
    - slug: importing-locations
      title: Importing Locations
      type: basic
---
While importing other things like people or assets, locations will  be created for you if they don't exist, sometimes you may want to import a large number of locations at one time before you begin adding other things.

You can **[find a sample CSV to start from in the source on Github](https://github.com/grokability/snipe-it/tree/master/sample_csvs)**.

<Image align="center" src="https://files.readme.io/834b7aa515ca97315fe684c3afa9a43de45214a8991482bc98f0d63179132e8e-frame_generic_light-20.png" />

# Mapping Location Fields

| Field     | Example                                | Required | Notes                               |
| :-------- | :------------------------------------- | :------- | :---------------------------------- |
| Name      | `Lisbon Headquarters`                  | Yes      |                                     |
| Address   | `123 Praça do Comércio`                | No       |                                     |
| Address 2 | `Suite H9`                             | No       |                                     |
| City      | `Lisboa`                               | No       |                                     |
| State     | `Lisbon`                               | No       |                                     |
| Country   | `PT`                                   | No       |                                     |
| Zip       | `1010-555`                             | No       |                                     |
| Phone     | `+351 333 555 555`                     | No       |                                     |
| Fax       | `+351 444 444 444`                     | No       |                                     |
| Currency  | `EUR`                                  | No       | Default currency for this location. |
| Notes     | `Main HQ of our super awesome company` | No       |                                     |
| Company   | `Grokabilidade, Inc`                   | No       |                                     |

<br />
