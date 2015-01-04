* What are controllers?
  * MVC - Where 'C' stands for controller. 
  * Controls the flow in a rails application.
  * As a standard, naming convention of a controller is plural(not mandatory) i.e., Users, Questions etc..
  * To generate controller `rails g controller users`
  * Always every controller inherits from `ApplicationController` where as `ApplicationController` inherits from `ActionController::Base`

* Controller actions: 
  * Every controller composes with set of actions.
  * Rails Routing decides which action of which controller should invoke for a particular route.
    <pre>
       GET /users/new => UsersController#new
    </pre>

* Application Controller
* Strong parameters, Request handling and rendering responses with views(HTTP, XML, JSON)