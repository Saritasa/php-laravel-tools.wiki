As we can guess controllers and actions names for API routes, we can scaffold guessed controllers as well, only what we need is to run console command:

```bash
$ php artisan make:api_controllers
```

and all guessed controllers will be generated.

## Configuring generation

API controllers generated according to [[same Swagger specification|API-routes-configuration#basic-configuration]] file that is used for API routes generation