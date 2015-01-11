### Class
* A class is itself an object, and an instance of the class Class
* When a new class is created, an object of type Class is initialized and assigned to a global constant


### Variables in a Ruby Class:
Ruby provides four types of variables:   

**Local Variables:**
 * variables that are defined in a method.
 * Local variables begin with a lowercase letter or _.  

**Instance Variables:** 
  * variables bound to an instance of a class
  * are preceded by the at sign (@) followed by the variable name.  
  * are available only for instances of a class

**Class Variables:** 
  * variables bound to an class and is a characteristic of a class.
  * are available across different objects.
  * are preceded by the sign @@ and are followed by the variable name.  
  * are available to both class methods and instance methods

**Global Variables:**  
  * are available across all the class
  * are always preceded by the dollar sign ($)

### Instance of a class
  * initialize
  * Getter and Setter method
    * define getter
    * define setter
    * attr_reader
    * attr_writer
    * attr_accessor
  * super

## Instance Methods and Class methods
  * bound to and called on instance of a class
  * bound to and called on a class
  * Difference between instance and class methods?
    * Class methods do not have access to instance methods or instance variables. However instance methods can access both class methods and class variables.

### method missing

### Module
 * A Module is a collection of methods and constants
 * Modules give you two major benefits.
   * Modules provide a namespace and prevent name clashes.
   * Modules implement the mixin facility.
 * require Statement: used to load ruby modules
 * include statement

### Multiple Inheritance in ruby
### Extend/Include