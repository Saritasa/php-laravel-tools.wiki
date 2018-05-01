Let's look to generated routes [example](https://github.com/Saritasa/php-laravel-tools/blob/master/tests/swagger/secureReach.php) again:

```php
$api->get('/pets', PetsApiController::class . '@index')->name('pets.index');
$api->post('/pets', PetsApiController::class . '@store')->name('pets.store');
$api->get('/pets/{id}', PetsApiController::class . '@show')->name('pets.show');
$api->delete('/pets/{id}', PetsApiController::class . '@destroy')->name('pets.destroy');
```

They have controller, action and even route names, but we don't say anything to package about our controllers and controller methods. How did it know? It's all about '_**implementation guessing**_' - package **suggest**, how each route can be implemented and generates routes definition based on this suggestions.

## Known routes definition

Sometimes we do not need guessing when we exactly know which controller, action and/or route name should be used, for example for [predefined authentication controllers](https://github.com/Saritasa/php-laravel-controllers/tree/master/src/Api). 

We can configure **known routes** details in package config (:gear:):

```php
'known_routes' => [
    'POST' => [
        '/auth' => [
            'controller' => AuthApiController::class,
            'action' => 'login',
            'name' => 'login',
        ],
    ],
    'DELETE' => [
        '/auth' => [
            'controller' => AuthApiController::class,
            'action' => 'logout',
            'name' => 'auth.logout',
        ],
    ],
],
```

Here we defined two **known routes**:

+ **POST:/auth** that should be handled by **AuthApiController**, **login()** method and roue should have name **'login'**
+ **DELETE:/auth** that should be handled by **AuthApiController**, **logout()** method and roue should have name **'auth.logout'**


For dynamic routes matching such as [RESTful](https://laravel.com/docs/controllers#restful-resource-controllers) requests for different resources we can configure **known routes** with resource name placeholder (:gear:):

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

This config successfully covers all CRUD methods and we can define own method for all resources, for example **'{{resourceName}}/count'** URL, that should call **count()** method in [[guessed controller|Route-implementation-suggestion#controller-name-guessing]].

## Controller name guessing

If route is declared in **known routes** configuration and controller name in this route is defined, then this controller name will be used, or it will be guessed.

Did you remember swagger operation **tags**, discussed in [[previous step|API-routes-configuration#routes-and-routes-block-descriptions]]?

First operation's **tag** intended as **resource name**, handled by this operation, for example **Users** tag as **Users** resource.

We are guess that in our application we have separate resource controller for each resource (according to [single responsibility principle](https://en.wikipedia.org/wiki/Single_responsibility_principle) and we can suggest, that _**Users**_ resource will be covered by _**Users**ApiController_

If operation tag is empty, then first part of operation path will be taken, pluralized and guessed as resource name:

'_/**orders**/{id}_' path guessed as _**Orders**_ resource and as _**Orders**ApiController_

> :information_source: See [[API Controllers configuration||API-Controllers#configuring-generation]] section for how to change controller name suffix

## Action name guessing

Again, just like with controllers, if action name in **known routes** for route path is defined, then it will be used, or it will be guessed.

Fortunately, swagger specification has [operationId](https://swagger.io/docs/specification/2-0/paths-and-operations/#operationid) config, that can be used as action name.

If **operationId** is not set then route path will be used to guess action name by following rules:

+ lower case of HTTP verb will be taken as action prefix (ex. **get**, **post**, **delete**)
+ all path parameters (like **{id}**) will be removed from URL, result string will be StudlyCased and prefixed with HTTP verb

for example:

_**GET**:/users_ => _**getUsers()**_

_**POST**:/users_ => _**postUsers()**_

_**GET**:/users/{id}_ => _**getUser()**_

_**PUT**:/users/{id}_ => _**putUser()**_

_**DELETE**:/users/{id}_ => _**deleteUser()**_

_**GET**:/users/roles/{type}/permissions/{subtype}_ => _**getUsersRolesPermissions()**_

_**GET**:/users/{id}/orders_ => _**getUserOrders()**_ :exclamation:

_**GET**:/users/{id}/orders/{orderId}_ => _**getUserOrders()**_ :exclamation:

> :exclamation: Please see two last examples, they have same action name because now only first part of path is recognized as single resource form (_**GET**:/users_ is recognized as _**getUsers()**_ and _**GET**:/user/{id}_ is recognized as _**getUser()**_, but rest part of route is not recognized)

## Route name guessing

If route name in **known routes** for route path is defined, then it will be used,or it will be guessed.

Route name is generated from resource name and [[action name|Route-implementation-suggestion#action-name-guessing]] by following pattern: '{resourceName}.{actionName}'.

For example for path _**GET:/users/{id}/orders/{orderId}**_ route name _**'users.getUsersOrders'**_ will be guessed

***

## Next step

Last route-generation related thing, [[configuring router >>>|API-Router]]