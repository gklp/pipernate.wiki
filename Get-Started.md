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
//members.php
class members extends Model{

  public $id;
  public $name;

  function members(){
     parent::Model();
  }
}
```

5) Also, there are two options in here. You can write functions or classes for service layer.
5.1) For functions

```PHP
 require_once '../system/DbService.php';  // core service class
 require_once MODELPATH.'members.php';    // model, at /models folders
  
 $members = new members();                // object of model
 $criteria =  new Criteria($members);     // Criteria API
  
 function get_member($id){
        
    global $dbservice;
    global $members;
    global $criteria;
        
    if(!empty($id)){
        $criteria->where("id",$id);
        return $members = $dbservice->select($criteria);
      } 
    }
   
    var_dump(get_member(1)); for testing
```

5.2) For Classes

```PHP
require_once '../system/DbService.php';  // core service class
require_once MODELPATH.'members.php';    // model, at /models folders

class member_service extends DbService {

    public function __construct(){
        parent::__construct();          //initialization DbService
    }

    /**
     *
     * Enter description here ...
     * @param unknown_type $id
     */
    public function get_user($id) {
        $model = new members();
        $this->criteria = new Criteria($model);
        $this->criteria->where("id", $id);
        return $this->select($this->criteria);
    }
}

var_dump(get_member(1));//for testing
```
