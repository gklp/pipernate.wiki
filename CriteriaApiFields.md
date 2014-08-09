> **fields($columns, $alias = null)**

**Native SQL:**
```SQL
SELECT  `name` AS `name` FROM members;
SELECT  `name` AS `ALIAS_NAME` FROM members;
```

**PHP:**
```PHP
$members = new members(); 
$criteria =  new Criteria($members); 
  
$criteria->fields("name");
print_r($dbservice->select($criteria));
  
$criteria->fields("name","ALIAS_NAME"); //with alias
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

            [2] => members Object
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

            [2] => members Object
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

        )

)
```