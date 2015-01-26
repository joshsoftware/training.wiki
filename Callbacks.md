### What are callbacks
* Callbacks are methods that contain business logic related to an ActiveRecord object.
* Callbacks get called at certain moments of an object's life cycle. i.e they will run whenever an ActiveRecord object is created, saved, updated, deleted, validated, or loaded from the database.
* Callbacks are just hooks into an ActiveRecord object's life cycle.
* Actions can be performed 'before', 'after', or 'around' ActiveRecord events, such as save, validate, or create.
* Callbacks are cumulative and can be chained one after the other.
* So you can have two actions which occur 'before_update' then those callbacks will be executed in the order they are occur.
* In order to use the available callbacks, you need to register them
* Use a callback only when the logic refers to state internal to the object.

### Callback Registration
* using methods
  ```ruby
    before_save :normalize_name
    def normalize_name
      puts "Survey name normalized"
      self.name = name.downcase.titleize
    end
  ```

* using block
  ```ruby
    before_save do
      self.desc = desc.downcase
    end
  ```

### Available Callbacks
  http://guides.rubyonrails.org/active_record_callbacks.html#available-callbacks

### Running and Skipping Callbacks
  http://guides.rubyonrails.org/active_record_callbacks.html#running-callbacks

### Halting Execution
The whole callback chain is wrapped in a transaction. If any before callback method returns exactly false or raises an exception, the execution chain gets halted and a ROLLBACK is issued; after callbacks can only accomplish that by raising an exception.

* ActiveRecord::Rollback exception raised
* other Exception are re-raised after Rollback

### Conditional Callbacks
example: Update the questions_count field in survey when question is added to it.
```ruby
  def update_survey_questions_count
    puts "Added/Destroyed question to survey #{self.survey.name}"
    qcount = self.survey.questions.count
    self.survey.update_attribute(:questions_count, qcount)
  end
```
* using Symbol
  ```ruby
    after_create :update_survey_questions_count, if: :survey_id
  ```

* using String
  ```ruby
    after_create :update_survey_questions_count, if: "survey_id"
  ```

* using Proc

  ```ruby
    after_destroy :update_survey_questions_count, if: Proc.new { |q| q.survey_id }
  ```

### Callback Classes
http://guides.rubyonrails.org/active_record_callbacks.html#callback-classes