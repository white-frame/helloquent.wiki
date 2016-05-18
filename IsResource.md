Map the controller to your eloquent Model.

## Implementation (`User` example)

Add a `protected property` called `$controller` into your model (eg `User.php`) :

```php
protected $controller = 'Path\To\UserController';
```

## Access

The controller will be accessed by :

```php
$user->controller
```