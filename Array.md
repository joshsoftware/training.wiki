### Array
1 What is an Array
  
  * **C definition:** "Array is a collection of similar elements stored in contiguous memory locations."
  
  * **Ruby definition:** is "Arrays are ordered, integer-indexed collections of any object."

2 Major difference between a 'C' and 'Ruby' array:
  - Elements of Ruby array may or may not be similar i.e. they are all objects but can be objects of      different class
  - Ruby arrays are bounded i.e. they have both lower and upper bound.
 
  ```ruby
    # example1
    arr1 = [1, 2, 3, 4, 5] # Array of similar elements

    # example2
    # array can have different types of elements
    arr = [1, "one", :one, [1, 2, 3], Array.new(2, 0), "two", 3.5]
    # => [1, "one", :one, [1, 2, 3], [0, 0], "two", 3.5]

    # example3
    # empty array 
    arr2 = Array.new
    arr2 = []

    # example4
    # array with default number of elements
    arr3 = Array.new(5) # value of elements is nil

    # array with default values

    # example5
    # use second argument only for natively immutable objects such as Symbols, numbers, true or false
    arr3 = Array.new(5, true)

    # example6
    # the problem
    prob_arr = Array.new(3, [])  # => [[], [], []]
    prob_arr[0] << "aditya" # => ["aditya"]
    p prob_arr # => [["aditya"], ["aditya"], ["aditya"]]

    # example7
    # use blocks instead
    arr3 = Array.new(5){[]} # => [[], [], [], [], []]
    arr3[0] << "aditya" # => ["aditya"]
    p arr3 # => [["aditya"], [], [], [], []]
  ```

3 Accessing elements of an Array

  * using index

    ```ruby
      # example8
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
      # example9
      # slice or subarray
      arr[0, 1]              # => [1]
      arr[0, 2]              # => [1, 2]
      arr[1, 2]              # => [2, 3]

      # example10
      # using range
      arr[0..2]              # => [1, 2, 3] 
      arr[0...2]             # => [1, 2]
      arr[3..-1]             # => [4, 5, 6]
    ```

4 Array operations (+, -, *, <<, <=>, &)

  ```ruby    
    # example11
    # concatenation
    [1, 2] + [3, 4]            # => [1, 2, 3, 4]

    # example12
    # difference
    [1, 2, 3, 4] - [1, 2]      # => [3, 4]

    # example13
    # repetition
    [1] * 3                    # => [1, 1, 1]
    [1, 2] * 3                 # => [1, 2, 1, 2, 1, 2]

    # example14
    # append 
    [1, 2, 3, 4] << 5          # => [1, 2, 3, 4, 5]
    [1, 2, 3, 4] << [5, 6]     # => [1, 2, 3, 4, [5, 6]]

    # example15
    # comparison
    [1, 2, 3] == [1, 2, 3]     # => true
    [1, 2, 3] == [1, 2]        # => false

    # example16
    [1, 2, 3] <=> [1, 2, 3]    # => 0
    [1, 2, 3] <=> [1, 2]       # => 1
    [1, 2, 3] <=> [1, 2, 3 ,4] # => -1

    # example17
    # intersection
    [1, 2, 3] & [1, 2, 3 ,4]   # => [1, 2, 3]
  ```

5 Iterating an Array
  * Using Loops
  * Using Iterator(each, each_with_index)

  ```ruby
    # example18
    arr = [1, 2, 3, 4, 5, 6]

    # example19
    # erase this from your memory.
    for element in arr do
      puts element
    end

    # example20
    arr.each do |element| 
      puts element
    end

    arr.each{ |element| puts element }

    # example21
    arr.each_with_index do |element, index| 
      puts "#{index} : #{element}"
    end

    # example22
    # you can even go reverse
    arr.reverse_each{ |element| puts element }

    # example23
    # loops are evil
    value = 0

    arr.each{|value| puts value}

    puts value           # => 0

    for value in arr do
      puts value
    end

    puts value           # => 6
  ```

6 Modifying and Removing elements from an Array
  * 'push' and 'pop'

    ```ruby
      # example24
      arr = [7, 3, 2, 1, 4, 2]               # => [7, 3, 2, 1, 4, 2]

      arr[0] = 9                             # arr = [9, 3, 2, 1, 4, 2]

      arr.push(1, 2, 3)                      # arr = [9, 3, 2, 1, 4, 2, 1, 2, 3]

      arr.pop                                # arr = [9, 3, 2, 1, 4, 2, 1, 2]

      arr.pop(2)                             # arr = [9, 3, 2, 1, 4, 2]

      arr.insert(1, 55, 54)                  # arr = [9, 55, 54, 3, 2, 1, 4, 2]
    ```

  * 'delete' and 'drop' (just to show the difference)

    ```ruby
      # example25
      # notice the difference between the 2 methods below
      arr.delete(54)                         # arr = [9, 55, 3, 2, 1, 4, 2]

      arr.drop(2)                            # => [3, 2, 1, 4, 2]
    ```

7 Sorting

  ```ruby
    # example26
    arr = [7, 3, 2, 1, 4, 2]                 # => [7, 3, 2, 1, 4, 2] 

    arr.sort                                 # => [1, 2, 2, 3, 4, 7]

    arr.sort{ |ele1, ele2| ele1 <=> ele2 }   # => [1, 2, 2, 3, 4, 7]

    arr.sort{ |ele1, ele2| ele2 <=> ele1 }   # => [7, 4, 3, 2, 2, 1] 

    # works on any type as long as it returns -1, 0 or 1
    ["one", "two", "ten", "eleven"].sort     # => ["eleven", "one", "ten", "two"]
  ```

8 Useful methods

  ```ruby
    size/length, count, empty?, include?, collect/map, any?, all?, take, drop, join
  ```

9 Generating Arrays from String

  ```ruby
    # example27
    str = "Hi my name is Aditya"
    str.split(" ")                         # => ["Hi", "my", "name", "is", "Aditya"]
  ```