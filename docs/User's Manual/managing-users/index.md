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

## Bulk actions for users

Open **People > List All**, select the users you want to work with, and choose an action from the dropdown. Check which users are selected before clicking **Go**. The actions shown depend on your permissions and which users you select.

- **Bulk Edit** updates fields such as department, manager, or permission groups. See [Bulk Editing Users](doc:bulk-editing-users).
- **Merge Users** consolidates duplicate accounts. See [Merging Duplicate Users](doc:merging-duplicate-users).
- **Email List of All Assigned** emails each selected user their assigned-items list. **Print All Assigned** opens a printable list.
- **Send Password Reset Link** sends a reset email to eligible users. The account must be active and have an email address. LDAP-imported accounts are excluded.
- **Bulk Checkin / Delete Users** clears assignments for selected users and lets you optionally delete their accounts.

To check in only selected license seats for one user, open **Licenses** on that user's record, select the seats, and choose **Checkin**.

### Bulk Checkin / Deleting Users

Choose **Bulk Checkin / Delete Users** and click **Go**. Review the selected users and their assignments on the confirmation page. If any assets are assigned, choose a status under **Update all assets for these users to this status**.

![2210](https://files.readme.io/3fae4be-Screenshot_2023-03-01_at_10.41.17_AM.png "Screenshot 2023-03-01 at 10.41.17 AM.png")

To also delete the accounts, select **Also soft-delete these users** before confirming.

![943](https://files.readme.io/e835ddd-Bulk_Checkin_Items_from_Users____Snipe-IT_Demo.png "Bulk_Checkin_Items_from_Users____Snipe-IT_Demo.png")

## Create a user who won't sign in

When adding a user who only needs to receive checked-out items, leave **This user can login** off. You can save the record without a password and still assign inventory to it.

## Troubleshoot as another user

A superuser listed in [`ALLOW_USER_IMPERSONATION`](/docs/configuration) can open a user's record and choose **Login as This User**. Enter a reason and confirm. Actions taken during the session are recorded as actions by the user you are impersonating. Other superusers are excluded from impersonation.

## Transfer assigned inventory to another user

Open the current user's record and choose **Transfer Items**. Select the replacement user, choose the assets, accessories, consumables, and licenses to move, and enter a reason. Snipe-IT checks in the selected items and checks them out to the replacement user. Items requiring acceptance send a new acceptance request. To consolidate two user records into one, use [Merge Duplicate Users](/docs/merging-duplicate-users).
