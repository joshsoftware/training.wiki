 Validations are used to ensure that all the constraint on object are satisfied.

For example

```ruby
class Employee
  attr_accessor :name, :employee_id

  def initialize(employee_id, name)
    @employee_id = employee_id
    @name = name
  end
end

```

Now object is valid only if employee_id is not nil and minimum length of name is 6 char. 

- Do above with ruby class (Validation using standard ruby class)
  - Write own instance method valid?
  - Write own instance method errors

```ruby
class Employee
  attr_accessor :name, :employee_id, :errors
      
  def initialize(employee_id, name)
    @employee_id = employee_id
    @name = name
    @errors = {}
  end

  def valid?
    errors[:employee_id] = "Employee id cananot be nil" if employee_id.nil? 
    errors[:name] = "Name is too short (minimum is 6 characters)" if name.length < 6
    errors.empty? ? true : false
  end
end
```

- Validation using active model without rails (with ex)

```ruby
require 'active_model'
class Employee
  attr_accessor :name, :employee_id
  
  include ActiveModel::Validations

  validates :employee_id, presence: true
  validates :name, length: { minimum: 6 }

  def initialize(employee_id, name)
    @employee_id = employee_id
    @name = name
  end
end
```

- How it's easy to add validation with rails 

Why we need model level validation instead of database level validation
Model-level validations are the best way to ensure that only valid data is saved into your database. They are not database specific and are convenient to test and maintain. Rails makes them easy to use, provides built-in helpers for common needs, and allows you to create your own validation methods as well.

- Creating custom validation methods

Further reading [http://edgeguides.rubyonrails.org/active_record_validations.html]