---
title: CLI Item Importer
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: importing
      title: Importing
      type: basic
    - slug: importing-users
      title: Importing Users
      type: basic
    - slug: importing-assets
      title: Importing Assets
      type: basic
    - slug: importing-licenses-1
      title: Importing Licenses
      type: basic
    - slug: importing-components
      title: Importing Components
      type: basic
    - slug: importing-accessories
      title: Importing Accessories
      type: basic
    - slug: importing-consumables
      title: Importing Consumables
      type: basic
---
While most people prefer to use the GUI importer, we do provide a command-line option for importing items. 

<Terminal>
  {`
                                                          # Run the importer via cli
                                                          $ php artisan snipeit:import path/to/your/file.csv
                                                          `}
</Terminal>

## Optional Arguments

| Option        | Values                             | Notes                                                                                       | Required |
| :------------ | :--------------------------------- | :------------------------------------------------------------------------------------------ | :------- |
| `--item-type` | `Asset`, `Accessory`, `Consumable` | Defaults to Asset                                                                           | No       |
| `--logfile`   | Any valid path                     | Defaults to `snipe-it-directory/storage/logs/importer.log`                                  | No       |
| `--verbose`   | None                               | Prints all information going to the log to screen as it processes.                          | No       |
| `--user_id`   | Integer representing user ID       | The user id to import assets as. Defaults to 1.                                             | No       |
| `--update`    | None                               | If flag is passed, the importer will attempt to update items instead of ignoring duplicates | No.      |

<br />