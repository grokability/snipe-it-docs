---
title: Connecting to Google Docs
excerpt: Connect to the Snipe-IT API from Google Docs
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
This is an example of a script that that can be used to sort assets by department. It takes a list of department names from column 1 of the sheet, and searches all the users within each department and spits out a list of assets with their url to a tab with that department name.

- Create a new Google sheet.
- Open script editor and paste in the code from below.
- At the top, enter your Snipe-it server URL and API key.
- Your API key can be created by choosing YourName > Manage API keys from the top right menu in Snipe-IT.
- In column 1, enter department names each in their own box.
- Create a new tab for each department that matches the name.
- Quit the sheet and relaunch. You should see a new menu option for Run Script.
- Select the Department names from column 1 and run the script. It will write asset urls to the appropriate tabs based on user's departments and the assets assigned to them.

The code is basically JavaScript but is specific to Google for how it accesses and writes to a sheet and makes web requests. If you are familiar with JavaScript, you should be able to manipulate the functions to make calls to the API for information on Hardware, Licenses, and anything else accessible by the API (instead of users from this example).
[block:code]
{
  "codes": [
    {
      "code": "//SETUP\nserverURL = 'https://yourserver.yourdomain.com/';\napiKey = 'your_long_api_key_here'\n\nfunction onOpen(e) {\n  createCommandsMenu();\n}\n\n//Create a menu option on the sheet to run the runGetAssetsByDepartment function\nfunction createCommandsMenu() {\n  var ui = SpreadsheetApp.getUi();\n      ui.createMenu('Run Script')\n      .addItem('Get Assets By Department', 'runGetAssetsByDepartment')\n      .addToUi();\n}\n\nfunction testGetUsersByDept(){\n  var output = getUsersByDept(\"The Office of Market & Comm\")\n  return output\n}\n\n\n//Get All Users for a department\n//Returns a list of user IDs\nfunction getUsersByDept(department) {\n  //Get the number of rows to use for the limit\n  //If you don't do this, snipe may return an incomplete list\n    var url = serverURL + 'api/v1/users?search=' + department;\n  var headers = {\n    \"Authorization\" : \"Bearer \" + apiKey\n  };\n  \n  var options = {\n    \"method\" : \"GET\",\n    \"contentType\" : \"application/json\",\n    \"headers\" : headers\n  };\n  \n  var response = JSON.parse(UrlFetchApp.fetch(url, options));\n  var limit = response.total\n  \n  //Now run the request again with the limit\n  \n  var url = serverURL + 'api/v1/users?search=' + department + '&limit=' + limit;\n  var headers = {\n    \"Authorization\" : \"Bearer \" + apiKey\n  };\n  \n  var options = {\n    \"method\" : \"GET\",\n    \"contentType\" : \"application/json\",\n    \"headers\" : headers\n  };\n  \n  var response = JSON.parse(UrlFetchApp.fetch(url, options));\n  var rows = response.rows;\n  var userIDs = []\n  \n  for (var i=0; i<rows.length; i++) {\n    var row = rows[i];\n    //if (row.department.name == department) {\n      var userID = row.id\n      userIDs.push(userID)\n      Logger.log(userIDs)\n    //}\n  }\n  return userIDs\n}\n\n\nfunction testGetAssetsByUser(){\n  getAssetsByUser(\"902\")\n}\n//Get assets for a user by id\n//Returns a list of assets by id\nfunction getAssetsByUser(userID) {\n  \n  var url = serverURL + 'api/v1/users/' + userID + '/assets';\n  var headers = {\n    \"Authorization\" : \"Bearer \" + apiKey\n  };\n  \n  var options = {\n    \"method\" : \"GET\",\n    \"contentType\" : \"application/json\",\n    \"headers\" : headers\n  };\n  \n  var response = JSON.parse(UrlFetchApp.fetch(url, options));\n  var rows = response.rows;\n  var assets = []\n  \n  for (var i=0; i<rows.length; i++) {\n    var row = rows[i];\n    if (row.category.name == \"Laptop\" || row.category.name == \"Desktop\" || row.category.name == \"2-in-1\") {\n      var asset = row.id\n      assets.push(asset)\n    }\n  }\n  return assets\n}\n\n\nfunction testGetAssetsByDepartment(){\n  getAssetsByDepartment(\"The Office of Market & Comm\")\n}\n//Get all Laptops and Desktops assigned to users of a specific Department\n\nfunction getAssetsByDepartment(department){\n  var assets = []\n  var userIDs = getUsersByDept(department)\n  for (var i=0; i<userIDs.length; i++) {\n    var userID = userIDs[i]\n    var assetIDs = getAssetsByUser(userID)\n    for (var j=0; j<assetIDs.length; j++){\n      var assetID = assetIDs[j]\n      assets.push(assetID)\n      }\n  }\n  var ss = SpreadsheetApp.getActive();\n  var assetsSheet = ss.getSheetByName(department)\n  //var lastRow = assetsSheet.getLastRow();\n  //if (lastRow != 0){\n  assetsSheet.clear()\n  //}\n  for (var k=0; k<assets.length; k++){\n    var asset = assets[k]\n    assetsSheet.appendRow([serverURL + \"/hardware/\" + asset])\n  }\n}\n\n\nfunction runGetAssetsByDepartment(){\n  //Get departments from selected cells\n  var ss = SpreadsheetApp.getActive();\n  var sh = ss.getActiveSheet();\n  var values = ss.getActiveRange().getValues()\n  var departments = []\n  for (var i=0; i<values.length; i++){\n    var department = values[i]\n    departments.push(department)\n  }\n  //Run getAssetsByDepartment with each department retrieved above\n  for (var j=0; j<departments.length; j++){\n    var department = departments[j]\n    getAssetsByDepartment(department)\n  }\n \n}\n",
      "language": "javascript"
    }
  ]
}
[/block]
Thanks to [@bricelabelle](https://github.com/bricelabelle) for this example script and [documentation](https://github.com/snipe/snipe-it/issues/6778)!