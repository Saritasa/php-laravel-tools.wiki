# Laravel application scaffold package
> **"Machines should work, people should think"**, -
> [IBM Pollyanna Principle](https://www.youtube.com/watch?v=PyBNR8ThrNQ)

In common cases Laravel project is a [REST](http://www.restapitutorial.com/lessons/httpmethods.html)-like application with some set of models that are managed by some user requests to certain urls, handled by API controlelrs.

## Application bricks

 + **Models**, unit of data in application
 + **Api Controllers**, handle user requests
 + **Api Routes**, url-requests to controller actions conductor
 + **FormRequests**, unit of user request with details, to which we can apply validation rules
 + **DTO**, used to transfer data between [application layers](https://en.wikipedia.org/wiki/Multitier_architecture#Three-tier_architecture)

***

## Next step

Each application starts from architecting where we plan which data should we store and which API-endpoints should we support. 

The result of designing our data is **Database Schema** and the result of our endpoints structure is [**Swagger Specification**](https://swagger.io/specification/). 

Both specifications we can use to scaffold our application with this package. Well, [[let's start >>>|Installation]]