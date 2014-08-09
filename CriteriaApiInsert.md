Criteria api with the insert operation we have tried to make this easier, object-oriented programming, as appropriate, the database table for your model, creating all objects with the study started from the top. For example;

```PHP
class members extends Model{

   public $id;
   public $name;

   function members(){
       parent::Model();
   }
}
```
**Class along with what we did ?**

This class members under the table, the post variables will be used on objects in our columns we said.

> **save($model, $returnInsertId = false)**

Save methodu gördüğünüz gibi iki parametre almaktadır. Ilk parametre yukarıda gördüğünüz gibi modelimiz, diğeri default bir değer bir false değeri almış olmakla beraber, size en son insert ettiğiniz verinin unique değeri olan misal "id" değerini return.

**PHP:**
```PHP
$members = new members();
$members->name = "Test Insert"; 
   
$dbservice->save($members);
```
The above yapinda we know, we have created the object model for our first set of values, and we just save($model) data, in our database, we save. Here that $returnInsertId = false value to true, you save($model, true) you the value of 21 donderece would.