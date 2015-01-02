### Array
* What is an Array
  
  **C definition:** "Array is a collection of similar elements stored in contiguous memory locations."

  **Ruby definition:** is "Arrays are ordered, integer-indexed collections of any object."

  Major difference between a 'C' and 'Ruby' array:
    - Elements of Ruby array may or may not be similar i.e. they are all objects but can be objects of      different class
    - Ruby arrays are bounded i.e. they have both lower and upper bound.
 
  ```ruby
    arr1 = [1, 2, 3, 4, 5] # Array of similar elements

    # array can have different types of elements
    arr = [1, "one", :one, [1, 2, 3], Array.new(2, 0), "two", 3.5]
    # => [1, "one", :one, [1, 2, 3], [0, 0], "two", 3.5]

    # empty array 
    arr2 = Array.new
    arr2 = []

    # array with default number of elements
    arr3 = Array.new(5) # value of elements is nil

    # array with default values

    # use second argument only for natively immutable objects such as Symbols, numbers, true or false
    arr3 = Array.new(5, true)

    # the problem
    prob_arr = Array.new(3, [])  # => [[], [], []]
    prob_arr[0] << "aditya" # => ["aditya"]
    p prob_arr # => [["aditya"], ["aditya"], ["aditya"]]

    # use blocks instead
    arr3 = Array.new(5){[]} # => [[], [], [], [], []]
    arr3[0] << "aditya" # => ["aditya"]
    p arr3 # => [["aditya"], [], [], [], []]
  ```

* Accessing elements of an Array
  * using index
    ```ruby
      arr = [1, 2, 3, 4, 5, 6] # => [1, 2, 3, 4, 5, 6]

      # positive index
      arr[0]                 # => 1
      arr[3]                 # => 4

      # negative index
      arr[-1]                # => 6
      arr[-2]                # => 5
    ```
  * partial array with range and slice
    ```ruby
      # slice or subarray
      arr[0, 1]              # => [1]
      arr[0, 2]              # => [1, 2]
      arr[1, 2]              # => [2, 3]

      # using range
      arr[0..2]              # => [1, 2, 3] 
      arr[0...2]             # => [1, 2]
      arr[3..-1]             # => [4, 5, 6]
    ```

* Array operations (+, -, *, <<, <=>, &)
  ```ruby    
    # concatenation
    [1, 2] + [3, 4]            # => [1, 2, 3, 4]

    # difference
    [1, 2, 3, 4] - [1, 2]      # => [3, 4]

    # repetition
    [1] * 3                    # => [1, 1, 1]
    [1, 2] * 3                 # => [1, 2, 1, 2, 1, 2]

    # append 
    [1, 2, 3, 4] << 5          # => [1, 2, 3, 4, 5]
    [1, 2, 3, 4] << [5, 6]     # => [1, 2, 3, 4, [5, 6]]

    # comparison
    [1, 2, 3] == [1, 2, 3]     # => true
    [1, 2, 3] == [1, 2]        # => false

    [1, 2, 3] <=> [1, 2, 3]    # => 0
    [1, 2, 3] <=> [1, 2]       # => 1
    [1, 2, 3] <=> [1, 2, 3 ,4] # => -1

    # intersection
    [1, 2, 3] & [1, 2, 3 ,4]   # => [1, 2, 3]
  ```

* Iterating an Array
  * Using Loops
  * Using Iterator(each, each_with_index)
  ```ruby
    arr = [1, 2, 3, 4, 5, 6]

    # erase this from your memory.
    for element in arr do
      puts element
    end

    arr.each do |element| 
      puts element
    end

    arr.each{ |element| puts element }

    arr.each_with_index do |element, index| 
      puts "#{index} : #{element}"
    end

    # you can even go reverse
    arr.reverse_each{ |element| puts element }

    # loops are evil

    value = 0

    arr.each{|value| puts value}

    puts value           # => 0

    for value in arr do
      puts value
    end

    puts value           # => 6
  ```

* Modifying and Removing elements from an Array
  * 'push' and 'pop'
    ```ruby
      arr = [7, 3, 2, 1, 4, 2]               # => [7, 3, 2, 1, 4, 2]

      arr[0] = 9                             # arr = [9, 3, 2, 1, 4, 2]

      arr.push(1, 2, 3)                      # arr = [9, 3, 2, 1, 4, 2, 1, 2, 3]

      arr.pop                                # arr = [9, 3, 2, 1, 4, 2, 1, 2]

      arr.pop(2)                             # arr = [9, 3, 2, 1, 4, 2]

      arr.insert(1, 55, 54)                  # arr = [9, 55, 54, 3, 2, 1, 4, 2]
    ```

  * 'delete' and 'drop' (just to show the difference)
    ```ruby
      # notice the difference between the 2 methods below
      arr.delete(54)                         # arr = [9, 55, 3, 2, 1, 4, 2]

      arr.drop(2)                            # => [3, 2, 1, 4, 2]
    ```

* Sorting
  ```ruby
    arr = [7, 3, 2, 1, 4, 2]                 # => [7, 3, 2, 1, 4, 2] 

    arr.sort                                 # => [1, 2, 2, 3, 4, 7]

    arr.sort{ |ele1, ele2| ele1 <=> ele2 }   # => [1, 2, 2, 3, 4, 7]

    arr.sort{ |ele1, ele2| ele2 <=> ele1 }   # => [7, 4, 3, 2, 2, 1] 

    # works on any type as long as it returns -1, 0 or 1
    ["one", "two", "ten", "eleven"].sort     # => ["eleven", "one", "ten", "two"]
  ```

* Useful methods
  ```ruby
    size/length, count, empty?, include?, collect/map, any?, all?, take, drop, join
  ```

* Generating Arrays from String
  ```ruby
    str = "Hi my name is Aditya"
    str.split(" ")                         # => ["Hi", "my", "name", "is", "Aditya"]
  ```