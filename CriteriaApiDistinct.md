> **distinct($column, $alias = null)**

**Native SQL:**
```SQL
SELECT DISTINCT(name) AS name FROM members;
SELECT DISTINCT(name) AS ALIAS_NAME FROM members;
```

**PHP:**
```PHP
$members = new members(); 
$criteria =  new Criteria($members);
$criteria->distinct("name");
        
print_r($dbservice->select($criteria));
   
$criteria->distinct("name","ALIAS_NAME"); //alias ile birlikte
   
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
                    [id] => 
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
                    [id] => 
                    [name] => Mikail
                    [className:private] => members
                    [classVars:private] => Array
                        (
                            [0] => id
                            [1] => name
                        )

                )

        )

)

ArrayList Object
(
    [arrayList:private] => Array
        (
            [0] => members Object
                (
                    [id] => 
                    [name] => 
                    [className:private] => members
                    [classVars:private] => Array
                        (
                            [0] => id
                            [1] => name
                        )

                    [ALIAS_NAME] => Gökalp
                )

            [1] => members Object
                (
                    [id] => 
                    [name] => 
                    [className:private] => members
                    [classVars:private] => Array
                        (
                            [0] => id
                            [1] => name
                        )

                    [ALIAS_NAME] => Mikail
                )

        )

)
```