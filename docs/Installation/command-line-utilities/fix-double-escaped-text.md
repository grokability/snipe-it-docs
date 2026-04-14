---
title: Fix Double-Escaped Text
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
In some circumstances, older data may have been escaped on the way into the Snipe-IT database, which means instead of seeing an apostrophe, you might see `Snipe&#39;s Laptop`, or `13-&#34; MacBook Pro`, etc. That shouldn't be happening with any newer data, but if you had older data that was affected, you can run: 
[block:code]
{
  "codes": [
    {
      "code": "php artisan snipeit:unescape",
      "language": "shell"
    }
  ]
}
[/block]
All this command line tool does is search for any `name` entity with an ampersand in it, then walks through the results and tries to decode them and save them, which can save a lot of time with larger datasets.
[block:code]
{
  "codes": [
    {
      "code": " foreach($classname::where(\"$field\",'LIKE','%&%')->get() as $row) {\n   $this->info('Updating '.$field.' for '.$classname);\n   $row->{$field} = html_entity_decode($row->{$field},ENT_QUOTES);\n   $row->save();\n   $count[$classname][$field]++;\n }",
      "language": "php"
    }
  ]
}
[/block]