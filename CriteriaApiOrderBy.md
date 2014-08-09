> **orderBy($column, $orderType = "ASC")**

**Native SQL:**
```SQL
SELECT FROM members LIMIT 0, 1;
```

**PHP:**
```PHP
$members = new members(); 
$criteria =  new Criteria($members);
$criteria->orderBy("id", "DESC");
        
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
                    [id] => 2
                    [name] => Mikail
                    [className:private] => members
                    [classVars:private] => Array
                        (
                            [0] => id
                            [1] => name
                        )

                )

            [1] => members Object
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

        )

)
```