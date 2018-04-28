Let's look to generated routes [example](https://github.com/Saritasa/php-laravel-tools/blob/master/tests/swagger/secureReach.php) again:

```php
$api->get('/pets', PetsApiController::class . '@index')->name('pets.index');
$api->post('/pets', PetsApiController::class . '@store')->name('pets.store');
$api->get('/pets/{id}', PetsApiController::class . '@show')->name('pets.show');
$api->delete('/pets/{id}', PetsApiController::class . '@destroy')->name('pets.destroy');
```

They have controller, action and even route names, but we don't say anything to package about our controllers and controller methods. How did it know? It's all about '_**implementation guession**_' - package **suggest**, how each route can be implemented and generates routes definition based on this suggestion.

## Controller name suggestion

If rote declared in known routes configuration and controller name in this route defined, then this contoller name will be used, else it will be guessed.

Did you remember swagger operation **tags**, discussed in [[previous step|API-routes-configuration#routes-and-routes-block-descriptions]]?

First operation's **tag** intended as **resource name**, handled by this operation, for example **Users** tag as **Users** resource.

We are guess that in our application we have separate resource controller for each resource (according to [single responsibility principle](https://en.wikipedia.org/wiki/Single_responsibility_principle) and we can suggest, that _**Users**_ resource will be covered by _**Users**ApiController_

If operation tag is empty, then first part of operation path will be taken, pluralized and guessed as resource name:

'_/**orders**/{id}_' path guessed as _**Orders**_ resource and as _**Orders**ApiController_

## Action name suggestion

Again, just like with controllers, if action name in known routes for route path is defined, then it will be used,else it will be guessed.

Fortunately, swagger specification has [operationId](https://swagger.io/docs/specification/2-0/paths-and-operations/#operationid) config that can be used as action name.

If **operationId** is not set then route path will be used to generate action name by following rules:

+ lower case of HTTP verb will be taken as action prefix (ex. **get**, *post**, *delete**)
+ 
## Known routes definition

```php
'known_routes' => [
    'GET' => [
        '/{{resourceName}}' => [
            'action' => 'index',
            'name' => '{{resourceName}}.index',
        ],
        '/{{resourceName}}/{id}' => [
            'action' => 'show',
            'name' => '{{resourceName}}.show',
        ],
    ],
    'POST' => [
        '/{{resourceName}}' => [
            'action' => 'store',
            'name' => '{{resourceName}}.store',
        ],
    ],
    'PUT' => [
        '/{{resourceName}}/{id}' => [
            'action' => 'update',
            'name' => '{{resourceName}}.update',
        ],
    ],
    'DELETE' => [
        '/{{resourceName}}/{id}' => [
            'action' => 'destroy',
            'name' => '{{resourceName}}.destroy',
        ],
    ],
],
```