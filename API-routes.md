## Second step - defining of API routes
We have models and now we can start manipulating them. We need to define [routes](https://laravel.com/docs/5.6/routing) that will reflect our API specification structure. Previously we're analyzed swagger specification and defines same routes in **routes/api.php** file. Each route should have  ***path***, ***Controller***, ***action*** and ***route name*** (optionally) and looks like following string:

```php
    // Dingo API router way:
    $api->get('/users', UsersApiController::class . '@index')->name('users.index');

    // Saritasa ApiResources[*] registrar way:
    $registrar->get('/users', UsersApiController::class, 'index', 'users.index');
```
[*] - [ApiResourceRegistrar](https://github.com/Saritasa/php-laravel-controllers/blob/master/src/Api/ApiResourceRegistrar.php) from [Saritasa/php-laravel-controllers](https://github.com/Saritasa/php-laravel-controllers) package
* **Path** we can take from swagger specification
* **Controller** should exist and should handle resource-specific requests, for example **User** rescource
* **action** is the name of method in controller
* **route name** is unique router identifier by which we can retrieve route information