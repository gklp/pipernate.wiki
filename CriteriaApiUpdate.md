> **update($criteria)**

**PHP:**
```PHP
$members = new members();   
$criteria = new Criteria($members);
$criteria->where("id", 21);

//changing model
$members->name = "Test update!"; 
//let's update
$dbservice->update($criteria);
```