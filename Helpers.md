##### `getColumns()`

Get the columns of your eloquent model.

```php
$userColumns = $user->getColumns($tablePrefix = false);
```

##### `isNullableColumn()`

Check if the eloquent model column could be null.

```php
if($user->isNullableColumn('email') {
    // The user email can be null
}
```