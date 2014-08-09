You don't write no more, native sql query. Criteria API helps to you. 

Previously, a sql clause and it mysql_query() method to give the results back to the calling related variables directly or throwing in the relevant fields . A classic, the following sql statement, from the block of code, let's follow.

```PHP
 $sqlString = " select * from members where id = $id ";
```

It has the following structure by converting your sql clauses of, and saved more easy, understandable and easy maintenance can be done.

```PHP
 $members = new members(); 
 $criteria =  new Criteria($members); 
 $criteria->where("id",$id); 
 $dbservice->select($criteria); 

 //SQL OUT: SELECT  * FROM members WHERE (`id` = '1');
```
The Model and criteria of the object once to create and use it all the time. Criteria under all supported the case below you can see from the table.

```PHP
 $criteria =  new Criteria($objectModel);
```

For the following examples, the above objects were taken as base.

| CriteriaAPI   | Criteria Syntax                                         |
| ------------- |---------------------------------------------------------|
| where         | where($column, $value)                                  | 
| limit         | limit($limitFrom, $limitCount)                          |
| orderBy       | orderBy($column, $orderType = "ASC") // default ASC     |
| distinct      | distinct($column, $alias = null)                        |
| count         | count($column, $alias = null)                           |  
| sum           | sum($column, $alias = null)                             |    
| fields        | fields($columns, $alias = null)                         |    
| in            | in($columnName, $inParameters)                          |   
| like          | like($columnName, $likeParameter)                       |   

Basic usage examples,

_where_ more detail > [[CriteriaApiWhere]]
```PHP
$criteria->where("id", 1);
$criteria->where("id>", 1);
$criteria->where("id<", 1); 
$criteria->where("id<>", 1); 
$criteria->where("id<=", 1);
$criteria->where("id>=", 1);
$criteria->where("id!=", 1);
```

_limit_  more detail > [[CriteriaApiLimit]]

```PHP
$criteria->limit(0, 10);
```  

_orderBy_ more detail > [[CriteriaApiOrderBy]]

```PHP
$criteria->orderBy("id", "DESC");
```  

_distinct_ more detail > [[CriteriaApiDistinct]]

```PHP
$criteria->distinct("id");
$criteria->distinct("id", "id-alias");
```  

_count_ more detail > [[CriteriaApiCount]]

```PHP
$criteria->count("id");
$criteria->count("id", "totalCount");
```  

_sum_  more detail > [[CriteriaApiSum]]

```PHP
$criteria->sum("id");
$criteria->sum("id", "totalSumValue");
``` 

`fields` more detail > [[CriteriaApiFields]]

```PHP
$criteria->fields("id,name");
$criteria->fields("id");
$criteria->fields("id,name","id-alias,name-alias");
``` 

_in_ more detail > [[CriteriaApiIn]]

```PHP
$criteria->in("id",Array(1,2...) );
```

_like_ more detail > [[CriteriaApiLike]]

```PHP
$criteria->like($name, "%go");
$criteria->like($name, "go%");
$criteria->like($name, "%go%");
```