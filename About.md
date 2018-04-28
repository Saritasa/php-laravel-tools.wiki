Laravel-tools is the package that is used to scaffold most common base Laravel application structure.

With this package you can generate few entities:

**Model (database table structure) based scaffold files:**
+ [DTO class](https://en.wikipedia.org/wiki/Data_transfer_object) to transfer model details between application layers, for example from form request to service via controller.
+ [Form Request](https://laravel.com/docs/validation#form-request-validation) to validate model details before they comes to controller

**Swagger specification based scaffold files:**
+ [API-routes](https://laravel.com/docs/routing) map URLs to controller methods (actions)
+ [API-controllers](https://laravel.com/docs/controllers) classes that handles user requests