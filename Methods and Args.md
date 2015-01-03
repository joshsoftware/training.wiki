##Sudoku

* Rules and Logic
* Approach
* Steps involved
  
##Coding the Solutions:
* `Length of Solution` Depending on the problem the size can vary from a few lines to a few thousand lines of code.
* `Peice by piece` Design your solutions in a step by step manner. Do not try to accomplish all ar once.
* `Redability` Each piece of your solution should be single purpose and should convey the intended meaning clearly.
* `Reusability` Someday in future you might apply an existing solution to newer problems.
* `Comments` Comment your, cause you cannot remember everything for too long.

##Methods in Ruby
Declaration Syntax
```ruby
def method_name(arg1, arg2, agr3, ...)
end
```
Calling method
`method_name`

Lets write some real method
```ruby
def meth_add(num1, num2)
  num1 + num2
end

result = meth_add(5, 7)
```

###Method Design
Methods implement the logic.
####Naming Conventions
* must begin with a lower-case letters only
* use camel_case
* name must convey the purpose
* suffix methods names with ! or ?

####Arguments
Arguments of a method are specific input to a method. The method performs logical operations on the arguments to deliver the desired  result.
Arguments are listed in the method signature at the time of definition.

####Return Values
Methods perform logic operation on input and return the result. It is not necessary for a ruby method to return a value explicitly.

####Default Return Value
A ruby method by default, returns the result of the last statement executed in the method body. 

###Type checking the arguments
Methods must handle the input correctly, in case of an ambiguity it is advisable to return a error response.
```ruby
def meth_add(num1, num2)
  return "Argument#1 is not a number." if !num1.is_a? Numeric
  return "Argument#2 is not a number." if !num2.is_a? Numeric
  num1 + num2
end
```
`meth_add(1, 5) #=> 6`

`meth_add("1", 2) #=> "Argument#1 is not a number."`

`meth_add(1, "2") #=> "Argument#2 is not a number."`

###Argument types in Ruby

  * Positional/Required Args
  ```ruby
  def pos_meth(arg1, arg2)
    "Recieved Call with args: #{method(__method__).parameters.map \
       {|arg|  "#{arg[1]} = #{eval arg[1].to_s}" }.join(', ')}"
  end
  ```

  * Args with default values
  ```ruby
  def default_meth(arg1, arg2 = 5)
    "Recieved Call with args: #{method(__method__).parameters.map \
       {|arg|  "#{arg[1]} = #{eval arg[1].to_s}" }.join(', ')}"
  end
  ```
  `default_meth(1, 2) #=> Recieved Call with args: arg1 = 1, arg2 = 2`
  `default_meth(1) #=> Recieved Call with args: arg1 = 1, arg2 = 5`

  * Optional Agrs


  * Keyword Args
  * Mandatory Args
  * Kwargs
  * Splat Args

* Function Chaining
  * How to
  * Advantages
  * Limit Chaining for readability
