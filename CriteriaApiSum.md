> **sum($column, $alias = null)**

**Native SQL:**
```SQL
SELECT  SUM(id) AS id FROM members;
SELECT  SUM(id) AS TOTAL FROM members;
```

**PHP:**
```PHP
 $members = new members();
 $criteria =  new Criteria($members); 
     
 $criteria->sum("id");
 print_r($dbservice->select($criteria));
   
 $criteria->sum("id","TOTAL"); //with alias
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
                    [id] => 10
                    [name] => 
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

                    [TOTAL] => 10
                )

        )

)
```