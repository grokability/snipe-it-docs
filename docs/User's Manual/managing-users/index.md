---
title: Managing Users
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
      slug: permissions
      title: Permissions
---
To manage users within your Snipe-IT system, simply click on the "People" link. **We recommend using permission groups (in Admin > Groups) to handle your user permissions, so that any additional granular permissions that get added down the line can be easily applied to all of the appropriate users without having to edit them one by one.**

A common setup for many organizations is to have a small handful of Superadmin or Admin users who do the checking in and checking out for the organization, and all of the other users are created without any special permissions. Users who are created without any management permissions will only be able to see items checked out to them, or items they have requested.

[Learn more about permissions here](doc:permissions).

## Bulk Checkin / Deleting Users

Snipe-IT allows you to bulk checkin items from all selected users with the option to delete the users at the same time using the Bulk Checkin option from the dropdown on the People page. 

Select the users you want to bulk checkin from and click the "Go" button. 

![2210](https://files.readme.io/3fae4be-Screenshot_2023-03-01_at_10.41.17_AM.png "Screenshot 2023-03-01 at 10.41.17 AM.png")

If you'd like to checkin all items from the user **and also delete them**, you can do so using the checkbox on the confirmation page that comes next:

![943](https://files.readme.io/e835ddd-Bulk_Checkin_Items_from_Users____Snipe-IT_Demo.png "Bulk_Checkin_Items_from_Users____Snipe-IT_Demo.png")

## Create a user who won't sign in

When adding a user who only needs to receive checked-out items, leave **This user can login** off. You can save the record without a password and still assign inventory to it.

## Troubleshoot as another user

A superuser listed in [`ALLOW_USER_IMPERSONATION`](/docs/configuration) can open a user's record and choose **Login as This User**. Enter a reason and confirm. Actions taken during the session are recorded as actions by the user you are impersonating. Other superusers are excluded from impersonation.

## Transfer assigned inventory to another user

Open the current user's record and choose **Transfer Items**. Select the replacement user, choose the assets, accessories, consumables, and licenses to move, and enter a reason. Snipe-IT checks in the selected items and checks them out to the replacement user. Items requiring acceptance send a new acceptance request. To consolidate two user records into one, use [Merge Duplicate Users](/docs/merging-duplicate-users).
