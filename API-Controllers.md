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

> :warning: If controller class that should be generated already exists then generation of this new controller class will be skipped.

## Controller methods

This package can guess not only [[route action name|Route-implementation-suggestion#action-name-guessing]], but  implementation also, so we can scaffold controller's method for this action.

Generated method will be generated with same parameters and types as in swagger specification.

> :warning: If parent controller class has same method name then in generated controller this method will be skipped regardless of method parameters (compatible or not). 
> It allows us to create some parent REST controller class with common CRUD methods and extend it with our resources controllers with minimum changes.
