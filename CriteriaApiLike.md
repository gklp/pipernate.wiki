> **like($columnName, $likeParameter)**

**Native SQL:**
```SQL
 SELECT  * FROM members WHERE (`name` LIKE 'gok%');
```
**PHP:**
```PHP
$members = new members(); 
$criteria =  new Criteria($members);    
$criteria->like("name", "gok%");

print_r($dbservice->select($criteria));
```

**OUT:**
```PHP
 ArrayList Object
(
    [arrayList:private] => Array
        (
            [0] => members Object
                (
                    [id] => 1
                    [name] => Gökalp
                    [className:private] => members
                    [classVars:private] => Array
                        (
                            [0] => id
                            [1] => name
                        )

                )

            [1] => members Object
                (
                    [id] => 7
                    [name] => Gökalp
                    [className:private] => members
                    [classVars:private] => Array
                        (
                            [0] => id
                            [1] => name
                        )

                )

        )

)
```