---
title: User Permissions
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
Snipe-IT uses Policies to determine whether a user should be able to view, edit, delete, etc a resource. 

The policies are location in `app/Policies`, and extend from `app/Policies/SnipePermissionsPolicy.php`, which does the more complex work of determining whether or not a user should be able to perform a specific action. 

To utilize these policies in a controller method, you would use something like:

```php
public function audit() {

    $this->authorize('audit', Asset::class);
    // Do authorized stuff here

}
```

If the authorization fails, it will return a forbidden error.

When editing blades, you can use the `@can` and `@cannot` short syntax.

For example, to determine whether or not to display the option to a logged in user, you would write:

```text
...
@can('view', \App\Models\Asset::class)
<li>
		 <a href="{{ route('assets.index') }}">
     <span>Assets</span>
     </a>
</li>
@endcan
...
```

## Permissions Considerations

While handling permissions is usually pretty straightforward, there are some areas where it can get a little complicated, not from a programming perspective, but from a logic perspective. For example, if a user can checkout assets, they inherently have to be able to view a list of users, locations and other assets, so that they can select them in the checkout interface.

Be sure to think though the implications of any permission policies you implement.
