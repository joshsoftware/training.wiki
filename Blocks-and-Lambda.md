In ruby everything is object. On which we can call methods.

Lets try calling some methods   
Example 1:   
```ruby 
  arr = [1, 2, 3, 4, 5, 6]  
  arr.reverse  
```

Lets break above method call:
  1. The object receiving the method
  2. The dot
  3. The method name

Example 2:
  ```ruby 
   arr.push(10)   
  ```

  Here we are passing arguments. We are calling methods "push" on arr object and passing an argument "10"


Example 3: 
  ```ruby
   arr.keep_if { |a| a < 4 }
  ```

  The code block


###  Blocks 
  1. It is a piece of code that can't be stored in a variable and isn't an object  
  2. It as either used to    
   *        pass as an argument to method      
   *        associate with a variable    
   *        define anonymous methods      
  3. Chunks of code between braces or between do-end  

<pre>
greet {puts 'Hello'}    
</pre>
<pre>
def calculation(a, b, operation)  
  operation.call(a, b)  
end

 puts calculation(5, 6, lambda { |a, b| a + b }) # addition   
 puts calculation(5, 6, lambda { |a, b| a - b }) # subtraction    
</pre>
*  The code in the block is not executed at the time it is encountered. Instead, Ruby remembers the context in which the block appears


### Yield  
Is a special key word in ruby. It is the implicit block that we pass to a method


<pre>
 def calculation(a, b)  
 yield(a, b)  
 end

 puts calculation(5, 6) { |a, b| a + b } # addition  
 puts calculation(5, 6) { |a, b| a - b } # subtraction  
</pre>

### Proc
Proc objects are blocks of code that have been bound to a set of local variables. Once bound, the code may be called in different contexts and still access those variables.
<pre>
def gen_times(factor)
  return Proc.new {|n| n*factor }
end`

times3 = gen_times(3)
times5 = gen_times(5)

times3.call(12)               #=> 36
times5.call(5)                #=> 25
times3.call(times5.call(4))   #=> 60

</pre>
### Lambda
addition = lambda {|a, b| a + b }

### When to use proc and lambda
A lambda is a piece of code that you can store in a variable, and is an object. The simplest explanation for a block is that it is a piece of code that can't be stored in a variable and isn't an object. It is, as a consequence, significantly faster than a lambda, but not as versatile and also one of the rare instances where Ruby's "everything is an object" rule is broken.

### Differences between Blocks and Procs

1. A proc (notice the lowercase p) is an instance of the Proc class.

`p = Proc.new { puts "Hello World" }`

In contrast, a block is just part of the *syntax* of a method call. It doesn’t mean anything on a standalone basis and can only appear in argument lists.


2. At most one block can appear in an argument list  

In contrast, you can pass multiple procs to methods.  


### Differences between Procs and Lambdas

Before I get into the differences between procs and lambdas, it is important to mention that they are both Proc objects.

<pre>
proc = Proc.new { puts "Hello world" }
lam = lambda { puts "Hello World" }

proc.class # returns 'Proc'
lam.class  # returns 'Proc'
</pre>


1. Lambdas check the number of arguments, while procs do not


<pre>
lam = lambda { |x| puts x }    # creates a lambda that takes 1 argument
lam.call(2)                    # prints out 2
lam.call                       # ArgumentError: wrong number of arguments (0 for 1)
lam.call(1,2,3)                # ArgumentError: wrong number of arguments (3 for 1)
</pre>


In contrast, procs don’t care if they are passed the wrong number of arguments.
<pre>
proc = Proc.new { |x| puts x } # creates a proc that takes 1 argument
proc.call(2)                   # prints out 2
proc.call                      # returns nil
proc.call(1,2,3)               # prints out 1 and forgets about the extra arguments
</pre>

As shown above, procs don’t freak out and raise errors if they are passed the wrong number of arguments. If the proc requires an argument but no argument is passed then the proc returns nil. If too many arguments are passed than it ignores the extra arguments.

2. Lambdas and procs treat the ‘return’ keyword differently
‘return’ inside of a lambda triggers the code right outside of the lambda code
<pre>
def lambda_test
  lam = lambda { return }
  lam.call
  puts "Hello world"
end

lambda_test                 # calling lambda_test prints 'Hello World'
</pre>
‘return’ inside of a proc triggers the code outside of the method where the proc is being executed

<pre>
def proc_test
  proc = Proc.new { return }
  proc.call
  puts "Hello world"
end

proc_test                 # calling proc_test prints nothing
</pre>