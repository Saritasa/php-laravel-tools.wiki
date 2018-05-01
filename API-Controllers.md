As we can guess controllers and actions names for API routes, we can scaffold guessed controllers as well, only what we need is to run console command:

```bash
$ php artisan make:api_controllers
```

and all guessed controllers will be generated.

## Configuring generation

API controllers generated according to [[same Swagger specification|API-routes-configuration#basic-configuration]] file that is used for API routes generation.

Other controller generation-related configs placed in `api_controllers` section of config.

General configuration keys of controllers generation is:

+ `path` - where all API controllers are located
+ `namespace` - which namespace should be used
+ `parent` - what is the parent class of generated API controllers
+ `template_file_name` - which template file should be used for controllers
+ `name_suffix` - name suffix that is used to [[guess controller name|Route-implementation-suggestion#controller-name-guessing]]

Most of this configs already filled by default values and not need to change them manually.