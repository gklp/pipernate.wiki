Database queries that you take as a result of returning to your data that shows how to use the documents. Here are 3 methods that need to be known.

* Criteria with returning of the data object to be used as screen printing.
* Criteria returning with a normal data directory, taken as normal, we know the methods of processing.
* The other is the base of the processing of the sql query, use of this structure, all of the following part of the code has been mentioned.

```PHP
$members = new members(); //model
   
//which data will delete ?
$criteria = new Criteria($members);

$members = $dbservice->select($criteria);
   
echo $members->size(); 
   
   //for usage;
   for($i=0;$i<$members->size();$i++){
         echo $members->get($i)->name;
         echo $members->get($i)->id;
   }

   //foreach usage
   foreach ($members->asArray() as $data){
        echo $data->name;
        echo $data->id;
   }
   
  /*
   * If all the only one from the list, if you want to get data
   * $members->get($index) usage;
   */
   //Model objects if you do not want to return.
   //Only in the classic series, such as rotate
   
   $criteria->asArray(); // the classic series
   $members = $dbservice->select($criteria);
   
  //for usage;
   for($i=0;$i<count($members);$i++){
         echo $members[$i]['name'];
         echo $members[$i]['id'];
   }
   
   //foreach usage
   foreach ($members as $data){
         echo $data['name'];
         echo $data['id'];
   }
   
   
   //Native SQL
   
   //mysqlQueryResultFetchArray()
   $dbservice->executeQuery("select * from members");
    while($p = $dbservice->getQueryResultFetchArray()){
       print_r($p);
    }
   
         
   //mysqlQueryResultFetchAssoc
   $dbservice->executeQuery("select * from members");
    while($p = $dbservice->getQueryResultAssocArray()){
       print_r($p);
    }
     
   $dbservice->connectionClose();
```

The above piece of code that you see in the normal set of criteria for use as our ($criteria->asArray();) terms and conditions of this, we give the results returned and the classical methods that we use.