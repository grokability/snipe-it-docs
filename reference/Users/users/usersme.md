---
title: /users/me
excerpt: Get details on the current user accessing the API
api:
  file: snipe-it-rest-api.json
  operationId: usersme
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
This API call will look up the user who is currently authenticated via API Bearer token.
[block:code]
{
  "codes": [
    {
      "code": "{\n\"id\":2\n\"avatar\":\"//gravatar.com/avatar/ea5075ac915b019f86eb19756665f20a\"\n\"name\":\"Snipe E. Head\"\n\"first_name\":\"Snipe E.\"\n\"last_name\":\"Head\"\n\"username\":\"snipe\"\n\"locale\":\"se_FI\"\n\"employee_num\":\"14130\"\n\"manager\":NULL\n\"jobtitle\":\"Power Plant Operator\"\n\"phone\":\"(535) 974-1823\"\n\"website\":NULL\n\"address\":\"9340 Holden Greens Suite 552 East Rozellatown, GA 71050-9116\"\n\"city\":\"Creminport\"\n\"state\":\"WA\"\n\"country\":\"Germany\"\n\"zip\":\"84977-6084\"\n\"email\":\"snipe@snipe.net\"\n\"department\":{\n\"id\":4\n\"name\":\"Client Services\"\n}\n\"location\":{\n\"id\":2\n\"name\":\"Lake Lelaland\"\n}\n\"notes\":\"Created by DB seeder\"\n\"permissions\":{\n\"superuser\":\"1\"\n}\n\"activated\":true\n\"ldap_import\":false\n\"two_factor_activated\":false\n\"two_factor_enrolled\":false\n\"assets_count\":0\n\"licenses_count\":0\n\"accessories_count\":0\n\"consumables_count\":0\n\"company\":{\n\"id\":3\n\"name\":\"Crona-Heller\"\n}\n\"created_at\":{\n\"datetime\":\"2021-06-29 21:00:03\"\n\"formatted\":\"Tue Jun 29, 2021 9:00PM\"\n}\n\"updated_at\":{\n\"datetime\":\"2021-06-29 21:00:03\"\n\"formatted\":\"Tue Jun 29, 2021 9:00PM\"\n}\n\"last_login\":NULL\n\"deleted_at\":NULL\n\"available_actions\":{\n\"update\":true\n\"delete\":true\n\"clone\":true\n\"restore\":false\n}\n\"groups\":NULL\n}",
      "language": "json"
    }
  ]
}
[/block]