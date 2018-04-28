In the [[beginning of route registration|API-routes#second-step---defining-of-api-routes]] we see three different ways to generate route definitions.

It is possible with the following configuration of routes generators (:gear:):

```php
// for DingoApi router generation
'route_generator' => ApiRouteGenerator::class,
// or for ApiResourceRegistrar router generation
'route_generator' => ApiRouteResourceRegistrarGenerator::class,
// or for ApiResourceRegistrar router with custom model class binding
'route_generator' => ApiRouteModelBindingResourceRegistrarGenerator::class,

// and

// DingoApi router group generation
'group_generator' => ApiRoutesGroupGenerator::class,
// or both ApiResourceRegistrar with and without model bindings generation
'group_generator' => ApiRoutesGroupResourceRegistrarGenerator::class,
```