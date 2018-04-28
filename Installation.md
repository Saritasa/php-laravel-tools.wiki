
Install the [saritasa/laravel-tools](https://github.com/Saritasa/php-laravel-tools) package as **dev** dependency:

```bash
$ composer require saritasa/laravel-tools --dev
```

If you use Laravel 5.4 or less,
or 5.5+ with [package discovery](https://laravel.com/docs/5.5/packages#package-discovery) disabled,
add the LaravelToolsServiceProvider in ``AppServiceProvider.php``:

```php
    public function register()
    {
        if ($this->app->environment() === 'local') {
            // If we are in local environment, enable some developer's tools
            ...
            $this->app->register(LaravelToolsServiceProvider::class);
            ...
        }
    }
```


***

## Next step

Let's [[configure this package >>>|Configuration]]