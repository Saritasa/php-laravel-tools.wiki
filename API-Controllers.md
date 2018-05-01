> :warning: If controller class that should be generated already exists, than this class will not be generated. 

As we can guess controllers and actions names for API routes, we can scaffold guessed controllers as well, only what we need is to run console command:

```bash
$ php artisan make:api_controllers
```

and all guessed controllers will be generated.

## Configuring generation

API controllers generated according to [[same Swagger specification|API-routes-configuration#basic-configuration]] file that is used for API routes generation.

Other controller generation-related configs placed in `api_controllers` section of config.

General configuration keys of controllers generation is (:gear:):

+ `path` - where all API controllers are located
+ `namespace` - which namespace should be used
+ `parent` - what is the parent class of generated API controllers
+ `template_file_name` - which template file should be used for controllers
+ `name_suffix` - name suffix that is used to [[guess controller name|Route-implementation-suggestion#controller-name-guessing]]

Most of this configs already filled by default values and not need to change them manually.

## Controller file

Controller file will be generated in `path` directory with given `namespace` and guessed controller name.

## Controller methods

This package can guess not only [[route action name|Route-implementation-suggestion#action-name-guessing]], but  implementation also, so we can scaffold controller's method for this action.

Generated method will be generated with same parameters and types as in swagger specification.

> :warning: If parent controller class has same method name then in generated controller this method will be skipped regardless of method parameters (compatible or not). 
> It allows us to create some parent REST controller class with common CRUD methods and extend it with our resources controllers with minimum changes.

## Route bindings

As Laravel has [route model bindings](https://laravel.com/docs/5.6/routing#route-model-binding) feature, this package can also guess model bindings usage. It is possible with the following configuration (:gear:):

```php
'swagger' => [
    'path_parameters_substitutions' => [
        'id' => [
            'name' => 'model',
            'type' => '{{resourceClass}}',
            'description' => 'Related resource model',
        ],
    ],
],
```

This configuration tells that in swagger specification **'id'** parameter in path (ex. _/users/{id}_) will be replaced with **'model'** parameter and type of this parameter will be replaced by [[guessed resource class name|Route-implementation-suggestion#controller-name-guessing]]

***

## Next step

Now, when we have all we need to accept user requests, we can start [[validate user input with Form Requests >>>|Form-Requests]]