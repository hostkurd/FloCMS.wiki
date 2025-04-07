# Get Started Using Flo CMS
- [Installation](#installation)
- [Using Database](#database)

## Installation

To Create a new project, install it via Composer:

```bash
composer create-project hostkurd/flocms
```

## Database

any database and interaction with data model will be made through the model file.<br><br>
The following example fetching a data from users table into $usars variable, where the name is (khalat or bnar):
```php
$users = $db->table('users')
            ->select('id, name, job')
            ->where('name','=','khalat')
            ->orWhere('name','=','bnar')
            ->get();
```
