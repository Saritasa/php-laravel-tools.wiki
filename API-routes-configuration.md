> :warning: Currently we use [WakeOnWeb/swagger](https://github.com/WakeOnWeb/swagger) that now can read only **Swagger v2.0** specification, keep it in mind

As you see in generated routes [example](https://github.com/Saritasa/php-laravel-tools/blob/master/tests/swagger/secureReach.php), each route has description, each block of routes has header and secure routes wrapped into routes group with security middleware. 

How it is possible? All the things is in verbose swagger file and configured package.

## Basic configuration

Where is compiled swagger file located (:gear:):

```php
'swagger' => [
    'path' => 'Artifacts/API/swagger.yaml',
],
```

Where is template for API routes file located ([default template](https://github.com/Saritasa/php-laravel-tools/blob/master/src/Templates/ApiRoutesTemplate) used) (:gear:):

```php
'api_routes' => [
    'template_file_name' => 'ApiRoutesTemplate',
],
```

Generated API routes file location (:gear:):

```php
'api_routes' => [
    'result_file_name' => 'routes/api.php',
],
```

All routes will be wrapped into routes group with the following middlewares (:gear:):

```php
'root_group_middlewares' => [
    'bindings',
],
```

## Security routes with middleware

Our swagger file has **AuthToken** [security definition](https://swagger.io/docs/specification/2-0/authentication/) and all routes with this security was wrapped into following group:

```php
// Routes under auth token security
$api->group(['middleware' => ['jwt.auth']], function (Router $api) {
```

> :information_source: Security definition is also used to generate group description: 
>
> ***AuthToken*** becomes *// Routes under **auth token** security*

It is possible with the following laravel-tools package configuration (:gear:):

```php
// Route middleware for security schemes
'security_schemes_middlewares' => [
    'AuthToken' => 'jwt.auth',
],
```

> :warning: Swagger specification supports more than one security specification per operation, but this package uses **only first**

## Routes and routes block descriptions

In our example we have pets-related routes placed together with _**Pets routes**_ header. It is possible with declared [tag](https://swagger.io/docs/specification/2-0/grouping-operations-with-tags/) in each operation.

Also, each route prepended with description, that is taken from operation. We take **summary** from operation or **description**, when summary is empty. It allows to build clear and described routes like the following, so, please, keep your swagger specification up-to-date and well-described:

```php
//////////////////
// Pets routes. //
//////////////////

// Creates a new pet in the store.  Duplicates are allowed
$api->post('/pets', PetsApiController::class . '@store')->name('pets.store');
// Deletes a single pet based on the ID supplied
$api->delete('/pets/{id}', PetsApiController::class . '@destroy')->name('pets.destroy');
```

> :exclamation: Swagger supports more than one tag per operation, but this package uses **only first** and uses it not only for routes block description, but as suggested resource name, so, please, place tags in such manner, where most first tag reflects handled by route resource:
>
> For example routes _**'/users'**_, _**'/users/{id}'**_, _**'/users/{id}/orders'**_ should be tagged with **Users** as a first tag
