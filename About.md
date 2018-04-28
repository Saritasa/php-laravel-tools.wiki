Laravel-tools is the package that is used to scaffold most common base Laravel application structure.

With this package you can generate few entities:

**Model (database table structure) based scaffold files:**
+ ## [DTO class](https://en.wikipedia.org/wiki/Data_transfer_object)

    To transfer model details between application layers, for example from Form Request to business-logic layer via Controller. Generated DTO for each model will extend [DTO class](https://github.com/Saritasa/php-common#dto) from Saritasa's package.

    Generated DTO class will contain same attributes as model has so, when you receives some DTO object, you can easy access DTO attribute or event fill your model data from DTO:
    ```php
    $userDto->first_name;
    $userModel->fill($userDto->toArray())
    ```

+ [Form Request](https://laravel.com/docs/validation#form-request-validation) - to validate model details before they comes to Controller

**Swagger specification based scaffold files:**
+ [API-routes](https://laravel.com/docs/routing) - URLs to Controller methods (actions) mapping
+ [API-controllers](https://laravel.com/docs/controllers) - Classes that handles user API requests