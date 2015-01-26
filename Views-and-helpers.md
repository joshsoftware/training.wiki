# Views
  * View used to displays responses that has been rendered by controller.
  * By default all views will be places on `app/views`
  * By standard `surveys` controller views will be placed under `app/views/surveys/.`

  ### Rendering Views
  * `render nothing: true` renders nothing
  * `render 'new'` renders new view which is under same controller
  * `render 'questions/show'` renders show view under questions controller
  * `render json: @surveys`  renders json responses
  * `render xml: @surveys` renders xml responses

# Helpers
  * Helpers are of two types: 
    * Inbuilt helpers
      * For example `text_field(:survey, :name)` will generates 
        `<input id="survey_name" name="survey[name]" type="text"/>`

      * There are helpers available to create forms like `form_for` or `form_tag`

    * Customer Helpers
      * All custom helpers will be place under `app/helpers`

# Layouts
  * What are layouts?
  * How to layout structure works?
  * How to set layout for a particular request?