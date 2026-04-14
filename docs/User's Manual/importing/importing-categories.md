---
title: Importing Categories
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
    - slug: categories
      title: Categories
      type: basic
---
While importing other things like assets, accessories, licenses, etc, categories will  be created for you if they don't exist, sometimes you may want to import a large number of categories at one time before you begin adding other things.

You can **[find a sample CSV to start from in the source on Github](https://github.com/grokability/snipe-it/tree/master/sample_csvs)**.

<Image align="center" src="https://files.readme.io/2c7217d652c942cb14190bb7d44e352391a32b593d2c3c70b46d8af5f8a19374-frame_generic_light-23.png" />

# Mapping Category Fields

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Field
      </th>

      <th>
        Example
      </th>

      <th>
        Required
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Name
      </td>

      <td>
        `Laptops & Desktops`
      </td>

      <td>
        Yes
      </td>

      <td>
        Name of the category
      </td>
    </tr>

    <tr>
      <td>
        Category Type
      </td>

      <td>
        `asset`
      </td>

      <td>
        Yes
      </td>

      <td>
        Type of category. This must be one of `asset`, `license`, `accessory`, `consumable`, `component`
      </td>
    </tr>

    <tr>
      <td>
        Notes
      </td>

      <td>

      </td>

      <td>
        No
      </td>

      <td>
        Notes associated with this category
      </td>
    </tr>

    <tr>
      <td>
        Require Acceptance
      </td>

      <td>
        `1` or `Yes`
      </td>

      <td>
        No
      </td>

      <td>
        Whether items within this category require the user to login to accept them.
      </td>
    </tr>

    <tr>
      <td>
        Checkin Email
      </td>

      <td>
        `1` or `Yes`
      </td>

      <td>
        No
      </td>

      <td>
        Whether items within this category will send an email to the user on checkin/checkout.
      </td>
    </tr>

    <tr>
      <td>
        Use Default EULA
      </td>

      <td>
        `1` or `Yes` or `True`
        `0` or `No` or `False`
      </td>

      <td>
        No
      </td>

      <td>
        Whether to use the default EULA (if one exists) from `Admin Settings > General`.
      </td>
    </tr>

    <tr>
      <td>
        EULA Text
      </td>

      <td>

      </td>

      <td>
        No
      </td>

      <td>
        Category-specific EULA text
      </td>
    </tr>
  </tbody>
</Table>

<br />
