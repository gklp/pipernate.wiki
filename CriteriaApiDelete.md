> **delete($criteria)**

**PHP:**
```PHP
$members = new members();
   
//which data will delete ?
$criteria = new Criteria($members);
$criteria->where("id", 21);
   
//let's delete
$dbservice->delete($criteria);
```