---
title: Vagrant (via Homestead)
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
If you prefer to use Vagrant to run Snipe-IT, you can use [Laravel Homestead](https://laravel.com/docs/5.2/homestead) to manage your installation. Homestead is basically a Vagrant image that already has all of the server components Snipe-IT needs, with some additional tools layered over it.

There is a [great Homestead primer](http://www.easylaravelbook.com/blog/2015/01/08/installing-and-configuring-homestead-2-dot-0-for-laravel-5/) here which will be useful in figuring out how Homestead works overall, but your overall steps will look like this:

[block:api-header]
{
  "type": "basic",
  "title": "Install Homestead"
}
[/block]
Homestead requires [Vagrant](http://www.vagrantup.com/) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads). User-friendly installers are available for all of the common operating systems, including OS X, Linux and Windows.
[block:code]
{
  "codes": [
    {
      "code": "vagrant box add laravel/homestead\n==> box: Loading metadata for box 'laravel/homestead'\n    box: URL: https://vagrantcloud.com/laravel/homestead\n==> box: Adding box 'laravel/homestead' (v0.2.2) for provider: virtualbox\n    box: Downloading: https://vagrantcloud.com/laravel/boxes/homestead/\n    versions/0.2.2/providers/virtualbox.box\n==> box: Successfully added box 'laravel/homestead' (v0.2.2) for 'virtualbox'!",
      "language": "shell"
    }
  ]
}
[/block]
Then install the Homestead cli tools using [Composer](http://getcomposer.org). 
[block:code]
{
  "codes": [
    {
      "code": "composer global require \"laravel/homestead=~2.0\"\nChanged current directory to /Users/wjgilmore/.composer\n./composer.json has been updated\nLoading composer repositories with package information\nUpdating dependencies (including require-dev)\n  - Installing symfony/process (v2.6.3)\n    Downloading: 100%\n\n  - Installing laravel/homestead (v2.0.8)\n    Downloading: 100%\n\nWriting lock file\nGenerating autoload files",
      "language": "text"
    }
  ]
}
[/block]
You can do this anywhere on your system, it doesn't have to be in a special Snipe-IT directory.)

After this command has completed, make sure your `~/.composer/vendor/bin` directory is available within your system PATH. This is because the laravel/homestead package includes a command-line utility (aptly named homestead) which you’ll use to create your Homestead configuration directory:
[block:code]
{
  "codes": [
    {
      "code": "homestead init\nCreating Homestead.yaml file... ok\nHomestead.yaml file created at: /Users/agianotto/.homestead/Homestead.yaml",
      "language": "text"
    }
  ]
}
[/block]
Next you'll want to edit your `Homestead.yml` file to look something like this:

[block:code]
{
  "codes": [
    {
      "code": "---\nip: \"192.168.10.10\"\nmemory: 2048\ncpus: 1\n\ndatabases:\n    - homestead\n\nauthorize: /Users/agianotto/.ssh/id_rsa.pub\n\nkeys:\n- /Users/agianotto/.ssh/id_rsa\n\nfolders:\n- map: /Users/agianotto/projects\nto: /home/snipe-it\n\nsites:\n- map: snipe-it.app\nto: /home/vagrant/Code/snipe-it/public\n\nvariables:\n- key: APP_ENV\nvalue: local\n",
      "language": "yaml"
    }
  ]
}
[/block]
In your Homestead.yml file, you'll be mapping the directory on your local machine to the Homestead instance, since Homestead simply shares files from your local computer.

Make sure you use the absolute path to the directories you want to share with your Homestead instance.
[block:api-header]
{
  "type": "basic",
  "title": "SSHing Into Your Homestead Instance"
}
[/block]
To SSH into your Homestead instance, run:
[block:code]
{
  "codes": [
    {
      "code": "ssh vagrant@127.0.0.1 -p 2222",
      "language": "text"
    }
  ]
}
[/block]
(Remember you already associated your Homestead instance with your SSH key in your Homestead.yml file.)

Please see the [Laravel Homestead configuration](https://laravel.com/docs/5.2/homestead#configuring-homestead) documentation for additional details on the Homestead confiuguration file.