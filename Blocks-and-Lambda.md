In ruby everything is object. On which we can call methods.

Lets try calling some methods   
Example 1:    
  >> arr = [1, 2, 3, 4, 5, 6]  
  >> arr.reverse  

Lets break above method call:
  * The object receiving the method
  * The dot
  * The method name

Example 2:
  >> arr.push(10)   

  Here we are passing arguments. We are calling methods "push" on arr object and passing an argument "10"


Example 3: 
  >> arr.keep_if { |a| a < 4 }

  The code block


###  Blocks 
* It is a piece of code that can't be stored in a variable and isn't an object
* It as either used to 
  *  pass as an argument to method
  *  associate with a variable
  *  define anonymous methods
* chunks of code between braces or between do-end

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



