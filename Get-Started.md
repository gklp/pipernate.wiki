# GET STARTED

This page shows, How Pipernate installs and works.
First of all, you must download source on Github.

1) Create your database and tables. Pipernate supports Mysql Driver for now.

2) Edit your Config.php file.

> Path> root / system / Config.php

> Url Path> https://github.com/rckcode/pipernate/blob/master/system/Config.php


```PHP
public $dbDriver        = "MysqlDriver";   //şuan mevcut olan
public $dburl           = "localhost";     //%99 böyledir
public $dbusername      = "root";          //database kullanıcı adınız.
public $dbpassword      = "";              //database şifreniz.
public $dbname          = "";              //database isminiz.
public $dbCharset       = "UTF8";          //chartset önerilen UTF8
```


3) If you connects successfuly to database, you must create your table object.