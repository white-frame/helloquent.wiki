Map the eloquent model into an http endpoint.

## Implementation (`User` example)

Add a `protected property` called `$endpoint` into your model (eg `User.php`) :

```php
protected $endpoint = 'user'; // This will map to http://www.my_app.com/user
```