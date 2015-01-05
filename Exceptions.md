1 What is an Exception?
  * Exception indicates some error occurred i.e. your code is not able to handle some scenario
  * In Ruby, terms this is called 'An exception is raised' and any further processing is stopped and the program is terminated
  * Every exception inherits from either the Exception class or a subclass of Exception class

```ruby
  # example1
  def divide(dividend, divisor = 1)
    dividend / divisor
  end

  puts divide(10, 2)              # => 5
  puts divide(10)                 # => 10

  # divide by zero
  puts divide(10, 0)
  # Exceptions/exception.rb:5:in `/': divided by 0 (ZeroDivisionError)

  # type mismatch
  puts divide(5, "one")
  # Exceptions/exception1.rb:5:in `/': String can't be coerced into Fixnum (TypeError)
```

2 Handling an Exception
  * Raising an exception halts program execution.
  * This is desired in some scenarios but we may still want to continue execution of the program.
  * `begin` and `rescue`
  * $!

  ```ruby
    # example2
    begin
      puts "Enter file path to display: "
      input_path = gets.chomp

      file = File.read(input_path)
      puts file
    rescue
      puts "-----------Exception occured-----------"
      puts $!
      file.close if file
    end
  ```

  ```ruby
    # example3
    begin
      puts "Enter file path to display: "
      input_path = gets.chomp

      file = File.read(input_path)
      puts file
    # catch the exception object of class Exception in 'e'
    rescue Exception => e
      puts "-----------Exception occured-----------"
      puts e.message
      file.close if file
    end
  ```

3 Raising an exception
  * When something goes wrong exception is raised
  * But you can also raise an exception i.e. take control of your code
  * `raise` or `fail` methods

  ```ruby
    # example4
    raise "Something went wrong..."
    # RuntimeError: Something went wrong...

    # example5
    raise(StandardError, "Something went wrong...")
    # StandardError: Something went wrong...

    # example6
    raise(StandardError, "Something went wrong...", ["abc", "xyz"]) # caller
  ```

  When you raise an exception the following things happen
    * Exception object is build and message and backtrace are set
    * Set the global error object ($!)
    * propagate the exception down the stack until it can re rescued

  * Notice the difference between `raise` with one parameter and `raise` with 2 or more parameters
  * `RuntimeError` is generic error class whose parent is `StandardError`
  * A rescue clause without an explicit `Exception` class will rescue all `StandardError` (and only those).
  * `raise` with a single string argument simply raises a `RuntimeError` exception with the string message that we've specified.

4 `retry` on Exception
  ```ruby
    # example7
    retries = 0
    begin
      puts "Enter file path to display: "
      input_path = gets.chomp

      retries += 1
      puts File.read(input_path)
    rescue Exception => e
      puts "-----------Exception occured-----------"
      puts e.message
      retry if retries < 3
    end
  ```

5 Custom Exceptions
  * Inheriting from `Exception` is not recommended when creating custom exceptions.
  * Instead inherit from `StandardError`.
  * This is because exceptions that inherit from `StandardError` deal with application level errors,
  * If you inherit `Exception` you might rescue system level exceptions

  ```ruby
    # example8
    class InvalidNameError < StandardError; end

    raise(InvalidNameError, "Something went wrong...")
  ```

  ```ruby
    # example9
    class NoNameError < StandardError; end

    class InvalidNameError < StandardError; end

    class NoMarksError < StandardError; end

    class InvalidMarksError < StandardError; end

    class Student
      attr_reader :name
      attr_accessor :marks_secured
    
      def initialize
        @marks_secured = {}
      end

    =begin
      def name=(name)
        @name = formatted_name(name)
      rescue StandardError => e
        puts e.message
      end
    =end

      def name=(name)
        # result_name = formatted_name(name)
        # begin is optional in a method
        # but exceptions before begin will not be rescued
        begin
          result_name = formatted_name(name)
        rescue NoNameError => e
          puts e.message
          @name = "Default"
        rescue InvalidNameError => e
          puts e.message
          @name = name.to_s.gsub(/[^[a-zA-Z\s]]/, "")
        else
          @name = result_name
          puts "This is an acceptable value for name!!!"
        ensure
          puts "Student name is set to #{@name}"
        end
      end

      def set_marks(subject, marks, total)
        # to avoid infinity
        raise InvalidMarksError, "Total cannot be zero" if total.to_f.zero?
        raise InvalidMarksError, "Marks obtained cannot be more than total" if marks.to_f > total.to_f
        @marks_secured[subject] = [marks, total]
      end

      def result
        percent = calculate_percentage
        puts "#{@name} has secured #{'%.2f' %  percent.round(2)}%"
      rescue
        # guess which exception is caught here for student 3
        puts "Please check the marks entered!!!"
      end

      def formatted_name(name)
        if name.nil? || (name.to_s.empty?)
          raise NoNameError, "You have not entered any name for the student."
        elsif (!name.is_a?(String) || name.match(Regexp.new(/[^[a-zA-Z\s]]/)))
          raise InvalidNameError, "You have entered an invalid name for the student."
        else
          name.split(" ").map(&:capitalize).join(" ")
        end
      end

      private

      def calculate_percentage
        average = @marks_secured.collect.each do |subject, values|
          values[0].to_f / values[1].to_f
          end

        ((average.reduce(:+) / average.size.to_f) * 100)
      end
    end

    puts "------------------------------------------------------"
    student1 = Student.new
    student1.name = "aditya shedge"
    student1.set_marks("english", 80, 100)
    student1.set_marks("maths",   90, 100)
    student1.set_marks("science", 85, 100)

    student1.result
    puts "------------------------------------------------------"
    student2 = Student.new
    student2.name = ""
    student2.name = 90
    student2.name = "adit9ya"

    student2.set_marks("english", 80, 100)
    student2.set_marks("maths",   70, 100)
    student2.set_marks("science", 75, 100)

    student2.result
    puts "------------------------------------------------------"
    student3 = Student.new
    student3.name = ""

    #student3.set_marks("science", 70, 0) # total is zero
    #student3.set_marks("science", 120, 100) # marks > total
    student3.result
  ```

6 Throw and Catch
  * `throw` transfers control to the end of the active catch block waiting for tag.
  * `throw` raises `ArgumentError` if there is no catch block for the tag.
  * The optional second parameter to `throw` supplies a return value for the catch block, which otherwise defaults to nil
  * If `throw` is not called, the block terminates normally, and the value of catch is the value of the last expression evaluated in `catch`.

  ```ruby
    # example10
    ["a", "b", "c"].each do |char|
      [1, 2, 3].each do |num|
        puts "#{char.upcase}-#{num}"
        break if "#{char.upcase}-#{num}" == "B-2"
      end
    end

    # example11
    catch (:found) do
      ["a", "b", "c"].each do |char|
        [1, 2, 3].each do |num|
          puts "#{char.upcase}-#{num}"
          throw(:found) if "#{char.upcase}-#{num}" == "B-2"
        end
      end
    end
  ```