Laravel-tools is the package that is used to scaffold most common Laravel application structure.

With this package you can generate few entities:

# Model based scaffold files


## Form Request

To validate model details before they comes to Controller.

Generated FormRequest for model will contain same attributes as model has with basic validation rules that we can get from database table structure that stores our models, such as type, max length and foreign key constraints:

```php
'user_id' => 'required|exists:users,id|integer',
'status_id' => 'nullable|exists:bid_statuses,id|integer',
'proposed_start_date' => 'required|date',
'days_count' => 'required|integer',
'proposal_attachment' => 'nullable|string|max:255',
```

# Swagger specification based scaffold files

+ [API-routes](https://laravel.com/docs/routing) - URLs to Controller methods (actions) mapping

> // TODO improve short description

+ [API-controllers](https://laravel.com/docs/controllers) - Classes that handles user API requests

> // TODO improve short description