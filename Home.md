# Laravel-tool scaffold package
> ### [Machines should work, people should think](https://www.youtube.com/watch?v=PyBNR8ThrNQ)

In common cases Laravel project is a [REST](http://www.restapitutorial.com/lessons/httpmethods.html)-like application, that have [resource controllers](https://laravel.com/docs/controllers#resource-controllers). These resources is a just some **Model** classes. When you creates your application from scratch these **Controllers** have basic behavior - they can return list of models, details about specific model, they can store new, update and destroy existing models, so, you should define such actions for each controller that handles your resources (models). Also we need to define **API routes** that conduct us to this controller actions and users can perform requests to our application.
In future, when our application grows, we add some additional logic to validate user input, that can be performed on **Request**-level according to some [validation rules](https://laravel.com/docs/validation)

**// TODO say something about services and repositories, but they are out of scope of this tool, probably need add link to saritasa laravel repositories package**

## So, from which bricks our base application structure consists of?

 + **Models**  that are unit of data in application
 + **Controllers** that are handle user requests
 + **Api Routes** that are mapping layer from user request to certain url to specific controller's action
 + **FormRequests** that are unit of user request to which we can apply validation rules

Each application starts from architect where we plan which data should we store and which user requests should we support. The result of designing our data is database schema (in most cases this is SQL-like database) and the result of our requests structure is [swagger specification](https://swagger.io/specification/).

## First step of application building - models

Let's imagine that firstly we're received Database Schema from your team Architect and we can start working on our application. What is our first step in this case? Yep, we can **start writing [model's](https://laravel.com/docs/eloquent)** that will have the same structure as our tables in database. We need to define model attributes, relations, type casting and etc. But wait, isn't it just a mechanic work? We're just translate structure from database-language to Laravel's language, isn't? 
Fortunately, there are already few solutions to generate models based on existing database structure and one of them is [reliese/laravel](https://github.com/reliese/laravel)  package that allows us to scaffold models with all details we need to start working with models in our application.

**// TODO - link to new page with installation, important configuration and usage examples, like in presentation**

## Second step - defining of API routes
Well, we have models and now we can start manipulating them! We need to provide way to perform some user requests to our application. These requests are declared in swagger specification and we should define [routes](https://laravel.com/docs/5.6/routing) in our application that will reflect API specification structure. Open **routes/api.php** file and... stop. Another mechanic work? Isn't swagger is structured definition of routes that we should translate to Laravel structure of routes again? Isn't common [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) requests can't be recognized by computer analysis or even [regular expression](https://regex101.com/r/XjThWK/1)?