Allows you to render your object based on a resource view folder.

## Implementation (`User` example)

Add a `protected property` called `$renderer` into your model (eg `User.php`) :

```php
protected $renderer = 'Path\To\UserRenderer';
```

And create your `UserRenderer.php` :

```php
use WhiteFrame\Helloquent\Renderer;

class UserRenderer extends Renderer
{
    protected $path = 'users';
}
```

It will load the following views : `index.blade.php`, `show.blade.php`, `create.blade.php`, `edit.blade.php` into the `users` folder.

Also, you can customize the handlers, check the `WhiteFrame\Helloquent\Renderer` class source.