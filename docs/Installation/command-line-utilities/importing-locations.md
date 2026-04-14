---
title: Importing Locations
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
The signature for this is:

<Terminal>
  {`
  						# Import locations 
            	$ php artisan snipeit:import-locations {filename}
            `}
</Terminal>

This importer will look in the `storage/private_uploads/imports` directory for your file, so you can just upload it using the Assets/Licenses/Etc importer, but call it directly from artisan.

It will update existing fields based on the values in the CSV.

The column names can be in any order, but they MUST be exactly:

|      |          |           |           |      |       |     |             |         |    |
| :--- | :------- | :-------- | :-------- | :--- | :---- | :-- | :---------- | :------ | :- |
| Name | Currency | Address 1 | Address 2 | City | State | Zip | Parent Name | Country | OU |

Additional included fields will not be imported.

This walks through the CSV records and first creates a "stub" of the parent locations, creating a record for their name if there is no matching name already in the locations table. It then loops through the CSV rows again and adds/updates all of the location records, which will also update those newly created parent stubs with their address, etc information if it's provided in the CSV.

If you blank out any of the information in the CSV for an existing location, it will blank out that value in the database for that location. If you don't want that to happen, you should make sure your CSV has correct, complete data or omit the column. (Name is obviously still required, but it's the only required field.)

Alternatively, you can use the Location Importer in the Import GUI in the app UI.