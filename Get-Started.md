# GET STARTED

This page shows, How Pipernate installs and works.
First of all, you must download source on Github.

1) Create your database and tables. Pipernate supports Mysql Driver for now.

2) Edit your Config.php file.

```PHP

//comment for path
//https://github.com/rckcode/pipernate/blob/master/system/Config.php

public $dbDriver        = "MysqlDriver";   //şuan mevcut olan
public $dburl           = "localhost";     //%99 böyledir
public $dbusername      = "root";          //database kullanıcı adınız.
public $dbpassword      = "";              //database şifreniz.
public $dbname          = "";              //database isminiz.
public $dbCharset       = "UTF8";          //chartset önerilen UTF8
```

3) If you connects successfuly to database, you must create your table object. 
Do not this manuel, we has just written a tool for classes of models. That's name is ModelCreator.php, you can find it in **system/modelcreator/ModelCreator.php**.

```PHP

 $m = new ModelCreator();
 $m->addTable("members");      // table name for model class
 $m->mapTables();                
 //$m->mapDatabase();          // or whole tables to model class

```

4) Check your model folders, "/models". We have created a model for table of members, it is looking like this.

```PHP
<?php
  class members extends Model{
    public $id;
    public $name;

    function members(){
       parent::Model();
    }
  }
?>
```