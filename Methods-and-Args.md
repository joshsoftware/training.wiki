> "good coders code, great reuse" - Peteris Krumins, catonmat.net

##Cows and Bulls

* Rules and Logic
* Approach
* Steps involved
  
##Coding the Solutions:
* `Length of Solution` Depending on the problem the size can vary from a few lines to a few thousand lines of code.
* `Peice by piece` Design your solutions in a step by step manner. Do not try to accomplish all ar once.
* `Redability` Each piece of your solution should be single purpose and should convey the intended meaning clearly.
* `Reusability` Someday in future you might apply an existing solution to newer problems.
* `Comments` Comment your code, cause you cannot remember everything for too long.


##Methods in Ruby
Declaration Syntax
```ruby
def method_name(arg1, arg2, agr3, ...)
end
```
Calling method
`method_name`

Lets write some real methods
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
* use snake_case for method names
* name must convey the purpose
* suffix methods names with 
  * ! - Dangerous methods modifying self, like flatten!
  * ? - Methods returning boolean values, like empty?
* use SCREAMING_SNAKE_CASE for other constants.
* More conventions on ruby-style-guide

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

`meth_add("1", 2)`
`#=> "Argument#1 is not a number."`

`meth_add(1, "2")`
`#=> "Argument#2 is not a number."`

###Argument types in Ruby

  * Positional/Required Args
  Arguments are accessed by position.
  ```ruby
  def pos_meth(arg1, arg2)
    "Received Call with args: #{method(__method__).parameters.map \
       {|arg|  "#{arg[1]} = #{eval arg[1].to_s}" }.join(', ')}"
  end
  ```
  
  `pos_meth("hello", 12)`
  `#=>Received Call with args: arg1 = hello, arg2 = 12`

  `pos_meth(12, "hello")`
  `#=>Received Call with args: arg1 = 12, arg2 = hello"`

  * Args with default values
  ```ruby
  def default_meth(arg1, arg2 = 5)
    "Received Call with args: #{method(__method__).parameters.map \
       {|arg|  "#{arg[1]} = #{eval arg[1].to_s}" }.join(', ')}"
  end
  ```

  `default_meth(1, 2)`
  `#=> Received Call with args: arg1 = 1, arg2 = 2`

  `default_meth(1)`  
  `#=> Received Call with args: arg1 = 1, arg2 = 5`

  * Splat Args /Optional Agrs
  All your arguments are available in a array
  ```ruby
  def optional_meth(*args)
    "Received Call with #{args.length} args: #{args.each{|a| a} }"
  end
  ```

  `optional_meth()`
  `#=>Received Call with 0 args: []`


  `optional_meth(1, 2, 3)`
  `#=>Recieved Call with 3 args: [1, 2, 3]`

  * Mandatory Keyword Args
  ```ruby
  def keyword_meth(arg1:, arg2:)
    "Received Call with args: #{method(__method__).parameters.map \
       {|arg|  "#{arg[1]} = #{eval arg[1].to_s}" }.join(', ')}"
  end
  ```

  `keyword_meth(arg1: 5, arg2: 56)`
  `#=>Received Call with args: arg1 = 5, arg2 = 56`

  `keyword_meth(arg1: 5)`
  `#=>missing keyword: arg2`

  * Keyword args with default values
  ```ruby
  def keyword_meth(arg1: 4, arg2: 5)
    "Received Call with args: #{method(__method__).parameters.map \
       {|arg|  "#{arg[1]} = #{eval arg[1].to_s}" }.join(', ')}"
  end
  ```

  `keyword_meth(arg1: 5, arg2: 56)`
  `#=>Received Call with args: arg1 = 5, arg2 = 56`

  `keyword_meth()`
  `#=>Received Call with args: arg1 = 4, arg2 = 5`

  * Ye Dil Maange more...
    ```ruby
    def keyword_meth(arg1: 4, arg2: 5, **more)
      "Received Call with args: #{method(__method__).parameters.map \
         {|arg|  "#{arg[1]} = #{eval arg[1].to_s}" }.join(', ')}"
    end
    ```

    `keyword_meth(arg1: 5, arg2: 56)`
    `#=>Received Call with args: arg1 = 5, arg2 = 56, more = {}`

    `keyword_meth()`
    `#=>Received Call with args: arg1 = 4, arg2 = 5, more = {}`

    `keyword_meth(tim: "I am Tim", tom: "Me Tom")`
    `#=>Received Call with args: arg1 = 4, arg2 = 5, more = {:tim=>\"I am Tim\", :tom=>\"Me Tom\"}`

    `keyword_meth(arg1: 23, arg2: 34, tim: "I am Tim", tom: "Me Tom")`
    `#=>Received Call with args: arg1 = 23, arg2 = 34, more = {:tim=>\"I am Tim\", :tom=>\"Me Tom\"}`
#TODO
Mixing different method args together

###Method Chaining
Method chaining is a very handy technique for invoking multiple methods at once. Not only does it improve the readability of the code, but it also reduces the amount of code needed when interacting with a class or an instance of a class.
`"HelloWorld".capitalize.swapcase`
`#=>hELLOWORLD`
  * How to
  ```
  class Chain
    def link1(value)
      @link1 = value
      self
    end

    def link2(value)
      @link2 = value
      self
    end
  end
  ``` 
  * Excercise - write code for
```
  > Speaker.say('hello').drink('water').output

  => The speaker says hello and drinks some water.

```
### DRY 
DRY is simply the acronym for "Don't repeat yourself."
two concepts: abstraction and modularity

Modularity is the degree to which a system's components may be separated and recombined.

Abstraction is a technique for managing complexity of computer systems. It works by establishing a level of complexity on which a person interacts with the system, suppressing the more complex details below the current level. The programmer works with an idealized interface (usually well defined) and can add additional levels of functionality that would otherwise be too complex to handle.