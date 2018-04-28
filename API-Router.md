In the [[beginning of route registration|API-routes#second-step---defining-of-api-routes]] we see three different ways to generate route definitions.

It is possible with the following configuration of routes generators (:gear:):

```php
// router generation for DingoApi
'route_generator' => ApiRouteGenerator::class,
// or router generation for ApiResourceRegistrar
'route_generator' => ApiRouteResourceRegistrarGenerator::class,
// or router generation for ApiResourceRegistrar with custom model class binding
'route_generator' => ApiRouteModelBindingResourceRegistrarGenerator::class,

// and

// router group generation for DingoApi
'group_generator' => ApiRoutesGroupGenerator::class,
// or router group generation for both ApiResourceRegistrar with and without model class bindings
'group_generator' => ApiRoutesGroupResourceRegistrarGenerator::class,
```

***

## Next step

Now, when API routes with suggested and known names generated, we can [[generate API controllers >>>|API-Controllers]]