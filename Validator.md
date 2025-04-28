
You can Use The flo cms built in Validator class
### Validator Rules:
* **String**: check for the input value whether is string or not.
* **Integer**: checks the input in is integer.
* **Max**: Checks the max character or value of the input text.
* **Min**: Checks the max character or value of the input text.
* **In**: the input value must be within the given data range or value.

### Sample Validator:
The following sample showcases the usage of the Flocms Validator.
```php
/* Sample Data */
$data = [
  'name'=>'John',
  'age'=>'25',
  'favorites'=>'painting'
];

/* Given Rules */
$rules = [
  'name' => 'required|string|min:3|max:12',
  'age'=>'reuired|integer|min:18||max:50',
  'favorites'=>'In:painting,tennis,sweeming'
];

/* Doing Validation */
try{
    Validator::validate($data, $rules);
    echo "passed!";
}
catch(ValidationException $e){
   echo $e->getMessage() ."<br>";
   foreach($e->getErrors() as $field => $errors){
     foreach($errors as $error){
         echo "$field: $error <br>";
     }
   }
}
```