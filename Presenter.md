Allows you to present your datas before sending them into your views.

## Convention

In the views, all your datas `SHOULD NOT` be displayed directly and `SHOULD` be read through the presenter.

Replace all your `$object->my_data` by `$object->present()->my_data`.

## Implementation (`User` example)

Add a `protected property` called `$presenter` into your model (eg `User.php`) :

```php
protected $presenter = 'Path\To\UserPresenter';
```

And create your `UserPresenter.php` :

```php
use WhiteFrame\Helloquent\Presenter;

class UserPresenter extends Presenter
{

}
```

(optionnal) Customize the display handler into your `UserPresenter` :

```php
public function last_name()
{
    return strtoupper($this->entity->last_name);
}
```

More informations into the [Laracasts/Presenter](https://github.com/laracasts/Presenter)