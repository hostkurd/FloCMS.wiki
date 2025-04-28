# Get Started Using Flo CMS
- [Installation](#installation)
- [Using Database](#database)

## Installation

### To Create a new project, install it via Composer:
Use the following command to create a floCMS project with the name `project-name`<br> you can change the `project-name` to your project name...

```bash
composer create-project hostkurd/flocms project-name
```

## Database

any database and interaction with data model will be made through the model file.<br><br>
**Create Connection Instance:**<br>
the following example will create a mysql connection instance.
```php
$db = new Database(new PDO('mysql:host=localhost;dbname=test','root','',[
PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
]));
```
<br><br>
The following example fetching a data from users table into $usars variable, where the name is (khalat or bnar):
```php
$users = $db->table('users')
            ->select('id, name, job')
            ->where('name','=','khalat')
            ->orWhere('name','=','bnar')
            ->get();
```
