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


1. Blocks - Each loop
* A Ruby block is a way of grouping statements, 
* associate with method invocations, almost as if they were parameters
* chunks of code between braces or between do- end
*  The code in the block is not executed at the time it is encountered. Instead, Ruby remembers the context in which the block appears
>> greet {puts 'Hello'} 

>>def calculation(a, b, operation)  
>>  operation.call(a, b)  
>>end

>> puts calculation(5, 6, lambda { |a, b| a + b }) # addition   
>> puts calculation(5, 6, lambda { |a, b| a - b }) # subtraction    


2. Yield  
Is a special key word in ruby. It is the implicit block that we pass to a method



>> def calculation(a, b)  
>> yield(a, b)  
>> end

>> puts calculation(5, 6) { |a, b| a + b } # addition  
>> puts calculation(5, 6) { |a, b| a - b } # subtraction  


3. Proc
4. Lambda
5. When to use proc and lambda


