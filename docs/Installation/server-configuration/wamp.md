---
title: WAMP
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
[block:parameters]
{
  "data": {
    "0-0": "Download install visual c++ redistributable for visual studio 2012 update 4. Install both x86 and x64 version",
    "0-1": "[download](http://www.microsoft.com/en-us/download/details.aspx?id=30679)",
    "1-0": "Download and install WAMP 32 bit",
    "1-1": "[download](https://sourceforge.net/projects/wampserver/files/WampServer%203/WampServer%203.0.0/wampserver3.0.6_x86_apache2.4.23_mysql5.7.14_php5.6.25-7.0.10.exe/download)",
    "2-0": "Download and install composer",
    "2-1": "[download](https://getcomposer.org/Composer-Setup.exe)"
  },
  "cols": 2,
  "rows": 3
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "1. Install Composer (composer.exe)"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/6c5f717-20db708c-cdd3-11e6-9781-814b4815a1ca.jpg",
        "20db708c-cdd3-11e6-9781-814b4815a1ca.jpg",
        582,
        467,
        "#f2f2f2"
      ],
      "caption": "Installing composer"
    }
  ]
}
[/block]
Browse to C:\wamp\bin\php\php7.0.10\php.exe. 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5d9c53d-7494f5fe-cdd3-11e6-9a57-6c82c4da7025.jpg",
        "7494f5fe-cdd3-11e6-9a57-6c82c4da7025.jpg",
        575,
        471,
        "#f2f2f2"
      ],
      "caption": ""
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "2. Select your version of PHP in WAMP"
}
[/block]
Select PHP 7+
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/824e7a3-94ae5f24-cdd3-11e6-9405-5e899d569aa9.jpg",
        "94ae5f24-cdd3-11e6-9405-5e899d569aa9.jpg",
        533,
        355,
        "#e3e5e7"
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "3. Set up your database"
}
[/block]
Open your MySQL console:
 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/d045f9d-a51f3626-cdd3-11e6-8b75-dc715fbd4164.jpg",
        "a51f3626-cdd3-11e6-8b75-dc715fbd4164.jpg",
        481,
        367,
        "#e2e3e5"
      ],
      "caption": ""
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/2925775-b4cc00f4-cdd3-11e6-8976-9eb53356a14d.jpg",
        "b4cc00f4-cdd3-11e6-8976-9eb53356a14d.jpg",
        588,
        182,
        "#040404"
      ],
      "caption": ""
    }
  ]
}
[/block]
Press enter for default password, or enter your master MySQL password if you changed it to something else previously.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/433719d-c6ebb6f8-cdd3-11e6-92f1-68ea56e3acf5.jpg",
        "c6ebb6f8-cdd3-11e6-92f1-68ea56e3acf5.jpg",
        597,
        279,
        "#040405"
      ]
    }
  ]
}
[/block]
Run the following commands to create and verify database:

[block:code]
{
  "codes": [
    {
      "code": "create database snipeit;\nshow databases;",
      "language": "shell"
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/75dc574-e2c93328-cdd3-11e6-9788-d176125079ef.jpg",
        "e2c93328-cdd3-11e6-9788-d176125079ef.jpg",
        594,
        426,
        "#040405"
      ]
    }
  ]
}
[/block]
Create a database user and grant access to your new snipeit database:
[block:code]
{
  "codes": [
    {
      "code": "create user snipe_user;\ngrant all on snipeit.* to 'snipe_user'@'localhost' identified by 'password123';",
      "language": "shell"
    }
  ]
}
[/block]
(Change `password123` in the example above to something more secure, please.)
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c29bc70-2969dd28-cdd4-11e6-85e1-38a071a2157d.jpg",
        "2969dd28-cdd4-11e6-85e1-38a071a2157d.jpg",
        582,
        394,
        "#040405"
      ]
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "4. Extract and configure Snipe-IT and run composer"
}
[/block]
Download and exact Snipe-IT to c:\wamp\www\snipe-it.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c66b6c6-3c370714-cdd4-11e6-8929-0f57eab1fde7.jpg",
        "3c370714-cdd4-11e6-8929-0f57eab1fde7.jpg",
        600,
        523,
        "#e9e9ea"
      ],
      "caption": ""
    }
  ]
}
[/block]
Edit `.env.example`
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5156417-558d95c0-cdd4-11e6-8226-cb6d717cbae8.jpg",
        "558d95c0-cdd4-11e6-8226-cb6d717cbae8.jpg",
        570,
        537,
        "#312921"
      ],
      "caption": ""
    }
  ]
}
[/block]
See the [Configuration](doc:configuration) options for more information on how to configure your Snipe-IT installation.

Save your edited `env.example` as `.env`
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/384a6b6-65e22486-cdd4-11e6-95f9-ac144f639355.jpg",
        "65e22486-cdd4-11e6-95f9-ac144f639355.jpg",
        727,
        503,
        "#eeedeb"
      ],
      "caption": ""
    }
  ]
}
[/block]
Open command prompt then change directory to `c:\wamp\www\snipe-it\`. Then run:
[block:code]
{
  "codes": [
    {
      "code": "composer install --no-dev --prefer-source",
      "language": "shell"
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5e4adf6-7ba0458c-cdd4-11e6-8926-5a6a1c4f47a0.jpg",
        "7ba0458c-cdd4-11e6-8926-5a6a1c4f47a0.jpg",
        600,
        117,
        "#040404"
      ],
      "caption": ""
    }
  ]
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "5. Generate your app key"
}
[/block]
Run:
[block:code]
{
  "codes": [
    {
      "code": "php artisan key:generate",
      "language": "shell"
    }
  ]
}
[/block]
This will update the app key in your `.env` file:


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/d5f6ee0-a9aa6426-cdd4-11e6-99ee-79e4f09db77e.jpg",
        "a9aa6426-cdd4-11e6-99ee-79e4f09db77e.jpg",
        342,
        458,
        "#322b23"
      ]
    }
  ]
}
[/block]

[block:callout]
{
  "type": "danger",
  "body": "Be sure to keep this app key in a safe place, as it is necessary for decrypting any encrypted fields you might add.",
  "title": "IMPORTANT"
}
[/block]

[block:api-header]
{
  "type": "basic",
  "title": "6. Update your virtual host settings"
}
[/block]
Edit `httpd.conf. Remember to the change http://yourcomputername to whatever address you wish to access Snipe-IT by. (These values are case-sensitive.)

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/092a1af-bc7fadea-cdd4-11e6-898f-0b7f9add2ef0.jpg",
        "bc7fadea-cdd4-11e6-898f-0b7f9add2ef0.jpg",
        500,
        503,
        "#302820"
      ]
    }
  ]
}
[/block]
Then restart WAMP:


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/f60a3e5-cef434c8-cdd4-11e6-82d7-d5747b130f0e.jpg",
        "cef434c8-cdd4-11e6-82d7-d5747b130f0e.jpg",
        280,
        361,
        "#223a92"
      ]
    }
  ]
}
[/block]
Then browse to the address you set up in httpd.conf, and you should see the [Pre-Flight & Setup](doc:pre-flight-setup)  screen. Follow the on-screen instructions, and you're all set.