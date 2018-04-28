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