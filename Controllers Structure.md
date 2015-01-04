* What are controllers?
  * MVC - Where 'C' stands for controller. 
  * Controls the flow in a rails application.
  * As a standard, naming convention of a controller is plural(not mandatory) i.e., Surveys, Questions etc..
  * To generate controller `rails g controller users`
  * Always every controller inherits from `ApplicationController` where as `ApplicationController` inherits from `ActionController::Base`

* Controller actions: 
  * Every controller composes with set of actions.
  * Each controller action is meant for single purpose i.e., save or update records. 
  * Rails Routing decides which action of which controller should invoke for a particular route.
    <pre>
       POST /surveys => SurveysController#create
   
       # app/controllers/surveys_controller.rb

       class SurveysController < ApplicationController
         def create
            @survey = Survey.new(params[:survey])
            
            if @suvery.save 
               flash[:notice] = "Survey Successfully saved"
               redirect_to surveys_path
            else
               render 'new'
            end
         end
       end
    </pre>

* Application Controller
* Strong parameters, Request handling and rendering responses with views(HTTP, XML, JSON)