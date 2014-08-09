> **in($columnName, $inParameters)**

Native SQL:
```SQL
SELECT  * FROM members WHERE (`id` IN ('1', '2'));
```

PHP:
```PHP
 $members = new members(); 
 $criteria =  new Criteria($members); 
 $criteria->in("id", Array(1,2));
 
 print_r($dbservice->select($criteria));
```

OUT:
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
                    [id] => 2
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
```