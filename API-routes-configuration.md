> Currently we use [WakeOnWeb/swagger](https://github.com/WakeOnWeb/swagger) that now can read only **Swagger v2.0** specification, keep it in mind

AS you see in generated routes [example](https://github.com/Saritasa/php-laravel-tools/blob/master/tests/swagger/secureReach.php), each route has description, each block of routes has header and secure routes wrapped into routes group with security middleware. 

How it is possible? All the things is in verbose swagger file and configured package

## Security routes with middleware
If your swagger file has [securityDefinitions](https://swagger.io/docs/specification/2-0/authentication/) section and endpoint in swagger uses one of this security definition, then we can configure package to handle this security scheme with our middleware: