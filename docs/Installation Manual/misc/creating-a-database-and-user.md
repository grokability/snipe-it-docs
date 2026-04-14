---
title: Creating a Database and User
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
[block:api-header]
{
  "type": "basic",
  "title": "Step 1: Login to MySQL/Maria as a root user"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "user@server:~$ mysql -u root -p\nEnter password:",
      "language": "text",
      "name": "ssh"
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Step 2: Create the Database"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "create database snipeit;",
      "language": "mysql",
      "name": "mysql"
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Step 3: Verify that it was created correctly"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "show databases;",
      "language": "mysql"
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Step 4: Create the Snipe-IT user"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "create user snipe_user;",
      "language": "mysql"
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "Step 5: Grant privileges while assigning the password"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "grant all on db_name.* to 'snipe_user'@'localhost' identified by 'YOUR_DB_PASSWORD_HERE';",
      "language": "mysql"
    }
  ]
}
[/block]
*Note: The localhost field usually doesn’t have to be edited, but you can set it to the specific address.