---
title: Regenerate Asset Tags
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
Though this is likely not something that would be necessary in most cases, Snipe-IT provides a command-line tool that allows you to regenerate all of your asset tags.

> ❗️ Important
>
> This action is data destructive. It will permanently overwrite all of your asset tags and cannot be undone.

From the Snipe-IT project root, via command line, run:

```text
php artisan snipeit:regenerate-tags
```

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Option
      </th>

      <th>
        Note
      </th>

      <th>
        Type
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `--start=`
      </td>

      <td>
        Override the next auto-increment in Admin > Asset Tags with this numeric value.
      </td>

      <td>
        Numeric value
      </td>
    </tr>

    <tr>
      <td>
        ` --output=`
      </td>

      <td>
        Display output.
      </td>

      <td>
        Options are `info`, `warn`, `error`, or `all`.
      </td>
    </tr>
  </tbody>
</Table>

After the asset tags are regenerated, you'll want to update your Admin > Asset Tags next auto increment setting.
