Pipernate Criteria API, except that you use as your normal, standard sql query allows you to run.

These methods are as follows.

* executeQuery($sqlString);
* getQueryResultFetchArray(); // with index
* getQueryResultAssocArray();
* resultCount();
* getQueryAffectedRows();
* setRealEscapeString($unescaped_string);
* connectionClose();

Insert after the operation should be executed.

* getInsertId($table);
* getLastInsertId();

> **executeQuery($sqlString)**

This is the standard method mysql_query() as you can think of. This methodun into standard sql query your value type, you can call.

**getQueryResultFetchArray()**

**PHP:**
```PHP
 $dbservice->executeQuery("select * from members");
 
 var_dump($dbservice->getQueryResultFetchArray());
```

**OUT:**
```PHP
Array
(
    [0] => 1
    [id] => 1
    [1] => Gökalp
    [name] => Gökalp
)
```

As you can see , in normal use, as I ran the sql query.

**PHP:**
```PHP
while($p = $dbservice->getQueryResultFetchArray()){
  print_r($p);
}
```

**getQueryResultAssocArray()**

**PHP:**
```PHP
$dbservice->executeQuery("select * from members");

print_r($dbservice->getQueryResultAssocArray());
```

**OUT:**
```PHP
Array
(
    [id] => 1
    [name] => Gökalp
)
```

**PHP:**
```PHP
while($p = $dbservice->getQueryResultAssocArray()){
  print_r($p);
}
```

**resultCount()**

mysql_query triggered by you at the time, the process of returning results that returns all of the example of our members in our database table row 3 data.

```PHP
$dbservice->executeQuery("select * from members");
print_r($dbservice->resultCount());
```

OUT:
```PHP
3
```