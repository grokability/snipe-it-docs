---
title: v3.6.2 Released
author: snipe
hidden: true
published_at: '2016-12-06T23:39:00.000Z'
---
Remember to run:

```shell
php composer.phar install --no-dev --prefer-source
php artisan config:clear
php composer.phar dump-autoload
php artisan migrate
```

**Changelog**

* fixed: Fixed issue that would prevent modal popup from saving a new asset model on the Create Assets interface
* added: