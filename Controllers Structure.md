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
</pre>
 
<pre>  
  # app/controllers/surveys_controller.rb
   
  class SurveysController # TODO: Needs to update
    def create
      @survey = Survey.new(survey_params) 

      if @survey.save 
         flash[:notice] = "Survey Successfully saved"
         redirect_to surveys_path
       else
          render 'new'
       end
     end
     
     private
     
     def survey_params
        params.require(:survey).permit(:name, :type)
     end
   end
  </pre>

* Parameters
  * parameters submit by the end-user while creating survey i.e., `survey: { name: '2011 census', type: 'census'}`
  * Strong parameters:
    * Using strong parameters we can whitelist a set of parameters.
    * Only white listed parameters will be allowed for mass assignment
    * `params.require(:survey).permit(:name, :type)`
