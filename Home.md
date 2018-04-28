# Laravel-tool scaffold package
> ### [Machines should work, people should think](https://www.youtube.com/watch?v=PyBNR8ThrNQ)

In common cases Laravel project is a [REST](http://www.restapitutorial.com/lessons/httpmethods.html)-like application, that have [resource controllers](https://laravel.com/docs/controllers#resource-controllers). These resources is a just some **Model** classes. When you creates your application from scratch these **Controllers** have basic behavior - they can return list of models, details about specific model, they can store new, update and destroy existing models, so, you should define such actions for each controller that handles your resources (models). Also we need to define **API routes** that conduct us to this controller actions and users can perform requests to our application.
In future, when our application grows, we add some additional logic to validate user input, that can be performed on **Request**-level according to some [validation rules](https://laravel.com/docs/validation)

Each application starts from architect where we plan which data should we store and which user requests should we support. The result of designing our data is database schema (in most cases this is SQL-like database) and the result of our requests structure is [swagger specification](https://swagger.io/specification/).

**// TODO say something about services and repositories, but they are out of scope of this tool, probably need add link to saritasa laravel repositories package**

## So, from which bricks our base application structure consists of?

 + **Models**  that are unit of data in application
 + **Api Controllers** that are handle user requests
 + **Api Routes** that are mapping layer from user request to certain url to specific controller's action
 + **FormRequests** that are unit of user request to which we can apply validation rules
 + **DTO** that is used to transfer data between [application layers](https://en.wikipedia.org/wiki/Multitier_architecture#Three-tier_architecture)