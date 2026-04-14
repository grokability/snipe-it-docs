---
title: User Permissions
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
Snipe-IT uses Policies to determine whether a user should be able to view, edit, delete, etc a resource. 

The policies are location in `app/Policies`, and extend from `app/Policies/SnipePermissionsPolicy.php`, which does the more complex work of determining whether or not a user should be able to perform a specific action.

To utilize these policies in a controller method, you would use something like:
[block:code]
{
  "codes": [
    {
      "code": "public function audit() {\n\n    $this->authorize('audit', Asset::class);\n    // Do authorized stuff here\n\n}",
      "language": "php"
    }
  ]
}
[/block]
If the authorization fails, it will return a forbidden error.

When editing blades, you can use the `@can` and `@cannot` short syntax.

For example, to determine whether or not to display the option to a logged in user, you would write:
[block:code]
{
  "codes": [
    {
      "code": "...\n@can('view', \\App\\Models\\Asset::class)\n<li>\n\t<a href=\"{{ route('assets.index') }}\">\n\t\t<span>Assets</span>\n\t</a>\n</li>\n@endcan\n...",
      "language": "html"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Creating New Permissions"
}
[/block]
If you're creating a new model or permission set, there are a few steps you have to take before all of these pieces work together.

 `SnipePermissionsPolicy` provides methods for handling the granular permissions used throughout Snipe-IT.  

Each "area" of a permission (which is usually a model, like Assets, Departments, etc), has a setting in `config/permissions.php` like `view`/`create`/`edit`/`delete` (and sometimes some extra stuff like `checkout`/`checkin`, etc.)

A Policy should exist for each of these models, however if they only use the standard `view`/`create`/`edit`/`delete` , the policy can be pretty simple, for example with just one method setting the column name. Let's say we're creating a new permission mask for a new model named `Florb`. 

We'll need to create a new Policy in `app/Policies`, named `FlorbPolicy`:
[block:code]
{
  "codes": [
    {
      "code": "<?php\n\nnamespace App\\Policies;\n\nuse App\\Policies\\SnipePermissionsPolicy;\n\nclass FlorbPolicy extends SnipePermissionsPolicy\n{\n    protected function columnName()\n    {\n        return 'florbs';\n    }\n}\n",
      "language": "php",
      "name": "app/Policies/FlorbPolicy.php"
    }
  ]
}
[/block]
We'll also need to tell the AuthServiceProvider to take that new policy into consideration. In `app/Providers/AuthServiceProvider.php`, we'll need to make sure we add `use App\Models\Florb` and `App\Policies\FlorbPolicy` - and then add the new policy into the protected `$policies` array:

[block:code]
{
  "codes": [
    {
      "code": "<?php\n\nnamespace App\\Providers;\n\nuse App\\Models\\Florb;\nuse App\\Policies\\FlorbPolicy;\n\n...\n  \n /**\n     * The policy mappings for the application.\n     *\n     * See SnipePermissionsPolicy for additional information.\n     *\n     * @var array\n     */\n    protected $policies = [\n        ...\n        Florb::class => FlorbPolicy::class,\n        ...\n    ];  \n\n...",
      "language": "php",
      "name": "app/Policies/AuthServiceProvider.php"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Permissions Considerations"
}
[/block]
While handling permissions is usually pretty straightforward, there are some areas where it can get a little complicated, not from a programming perspective, but from a logic perspective. For example, if a user can checkout assets, they inherently have to be able to view a list of users, locations and other assets, so that they can select them in the checkout interface.

Be sure to think through the implications of any permission policies you implement.