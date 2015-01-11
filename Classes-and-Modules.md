Variables in a Ruby Class:
Ruby provides four types of variables:   

Local Variables: Local variables are the variables that are defined in a method. Local variables are not available outside the method. You will see more details about method in subsequent chapter. Local variables begin with a lowercase letter or _.  

Instance Variables: Instance variables are available across methods for any particular instance or object. That means that instance variables change from object to object. Instance variables are preceded by the at sign (@) followed by the variable name.  

Class Variables: Class variables are available across different objects. A class variable belongs to the class and is a characteristic of a class. They are preceded by the sign @@ and are followed by the variable name.  

Global Variables: Class variables are not available across classes. If you want to have a single variable, which is available across classes, you need to define a global variable. The global variables are always preceded by the dollar sign ($).   

* What is Class
  * local variable
  * instance variable
  * global variable
  * super method
  * method missing
This class is as yet incomplete. For a class to justify its existence, it needs to have two distinct features:

State
A class must have some kind of state that defines the attributes of its instances. In the case of a simple rectangle, this could simply be its length and breadth.

Behaviour
A class must also do something meaningful. This is achieved by the programmer adding methods to the class that interact with its state to give us meaningful results.
  
* Instance of Class
  * def initialize
* What is modules
* Mixins/Inheritance
* Extend/Include
