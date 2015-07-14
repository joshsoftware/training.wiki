 Validations are used to ensure that all the constraint on object are satisfied.

For example, let say you have user class and you have field name. You may want length should be minimum 6 character long

- Do above with ruby class (Validation using standard ruby class)
  - Write own instance method valid?
  - Write own instance method errors
- Validation using active model without rails (with ex)
- How it's easy to add validation with rails 

Why we need model level validation instead of database level validation
Model-level validations are the best way to ensure that only valid data is saved into your database. They are not database specific and are convenient to test and maintain. Rails makes them easy to use, provides built-in helpers for common needs, and allows you to create your own validation methods as well.

- Creating custom validation methods

Further reading [http://edgeguides.rubyonrails.org/active_record_validations.html]