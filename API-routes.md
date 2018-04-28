## Second step - defining of API routes
We have models and now we can start manipulating them. We need to define [routes](https://laravel.com/docs/5.6/routing) that will reflect our API specification structure. Previously we're analyzed swagger specification and defines same routes in **routes/api.php** file. Each route should have  ***path***, ***Controller***, ***action*** and ***route name*** (optionally) and looks like following string:

```php
// Dingo API router way:
$api->get('/users/{id}', UsersApiController::class . '@show')->name('users.show');

// Api Resource Registrar[1] way:
$registrar->get('/users/{id}', UsersApiController::class, 'show', 'users.show');

// Api Resource Registrar with models binding[2] way:
$registrar->get('/users/{model}', UsersApiController::class, 'show', 'users.show', ['model' => User::class]);
```

> [1] - [ApiResourceRegistrar](https://github.com/Saritasa/php-laravel-controllers/blob/master/src/Api/ApiResourceRegistrar.php) from [Saritasa/php-laravel-controllers](https://github.com/Saritasa/php-laravel-controllers) package
>
> [2] - Extended with model binding ApiResourceRegistrar from package that now in development but will be available soon

We can define API routes with not existing controllers and methods and them create it or we can firstly create controllers and then write API routes and point to it's methods.

One disadvantage is that we need to define each route manually, even when it is common RESTful resources routes.

## Generate API Routes by Swagger

> :warning: Currently we use [WakeOnWeb/swagger](https://github.com/WakeOnWeb/swagger) that now can read only **Swagger v2.0** specification, keep it in mind

With our package we can scaffold all API routes by one console command:

```bash
$ php artisan make:api_routes
```
and all routes will be declared with suggested controllers, actions and route names.

> :information_source: See test generated routes example ([minimal](https://github.com/Saritasa/php-laravel-tools/blob/master/tests/swagger/minimal.php), [extended](https://github.com/Saritasa/php-laravel-tools/blob/master/tests/swagger/secureReach.php)) from test swagger specification ([minimal](https://github.com/Saritasa/php-laravel-tools/blob/master/tests/swagger/minimal.yaml), [extended](https://github.com/Saritasa/php-laravel-tools/blob/master/tests/swagger/secureReach.yaml))

***

## Next step

How it's works and how to [[configure routes generation >>>|API-routes-configuration]]

Generate [[API Controllers >>>|API-Controllers]]