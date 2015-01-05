### Hash
1 What is an Hash
  * Hash is a collection of key and value pairs
  * Every key has a corresponding value.
  * Keys are unique in a hash. Values may not be.
  * Hash are mainly used to lookup values really fast (in O(1) time).
  * Hashes in Ruby are always ordered i.e. the order in which elements are entered is always maintained.

2 How to create a Hash and what type of elements can be added to Hash.

  ```ruby
    # example1
    # empty hash
    hash = {}
    hash = Hash.new

    hash[0]                     # => nil

    # example2
    # hash with default value for missing keys
    hash = Hash.new("default")

    hash[0]                     # => "default"

    # example3
    hash = {1 => "one", 2 => "two", 3 => "three"}
    hash[1]                     # => "one"
    hash[4]                     # => nil

    # example4
    hash.default = "NA"
    hash[4]                     # => "NA"
  ```
3 Accessing elements of an Hash
  * []
    ```ruby
      # example5
      info = {"aditya" => {"mobile" => "+91 987654321", "home" => "(020) 27654321"},
              "deepak" => {"mobile" => "+91 888888888", "work" => "(020) 87654321"}
             }

      info["aditya"]                    # => {"mobile"=>"+91 987654321", "home"=>"(020) 27654321"} 
      info["aditya"]["mobile"]          # => "+91 987654321"

      info["aditya"]["work"]            # => nil
      info["deepak"]["work"]            # => "(020) 87654321"

      # example6
      # what types can you use as a key
      info = {"aditya" => {:mobile => "+91 987654321",
                           home: "(020) 27654321",
                           ["work", "extn"] => "(020) 27654321"
                          },
              "deepak" => {:mobile => "+91 888888888",
                           "work" => ["(020) 87654321", "(020) 87654322"]
                          }
             }

      info["aditya"]       
      # => {:mobile=>"+91 987654321", :home=>"(020) 27654321", ["work", "extn"]=>"(020) 27654321"}

      # example7
      # string and symbols are different
      info["aditya"]["mobile"]          # => nil
      info["aditya"][:mobile]           # => "+91 987654321"

      # example8
      # string and array are used as keys below
      info["aditya"][["work", "extn"]]  # => "(020) 27654321"

      # value is an array
      info["deepak"]["work"]            # => ["(020) 87654321", "(020) 87654322"]
    ```

  * 'keys' and 'values' methods
    ```ruby
      # example9
      info.keys                         # => ["aditya", "deepak"]
      info.values
      # => [{:mobile=>"+91 987654321", :home=>"(020) 27654321", ["work", "extn"]=>"(020) 27654321"},                   {:mobile=>"+91 888888888", "work"=>["(020) 87654321", "(020) 87654322"]}]
    ```
  * 'key?', 'value?' methods
    ```ruby
      # example10
      theory = {"english"=> 70, "history"=> 85, "maths"=> 83}
      theory.key?("english")              # => true

      theory.value?(85)                   # => true 
      theory.value?(89)                   # => false
    ```

4 Iterating an Hash using Iterator
  * hashes are not meant to be iterated but used to lookup values
  * nonetheless you can still loop/iterate over them.

  ```ruby
    # example11
    value = 0

    # use iterators, looping is evil
    info.each do |key, value|
      puts key
      puts value
    end

    puts key
    puts value

    # example12
    for key, value in info do
      puts key
      puts value
    end

    puts key                          # key = "deepak"
    puts value                        
    # value = {:mobile=>"+91 888888888", "work"=>["(020) 87654321", "(020) 87654322"]}
  ```

5 Modifying and Removing elements from an Hash
  * merge and merge!
  * clear

    ```ruby
      # example13
      theory = {"english" => 70, "history" => 80, "maths" => 83}

      theory["history"] = 85        # theory = {"english"=>70, "history"=>85, "maths"=>83}

      theory["science"] = 90        # theory = {"english"=>70, "history"=>85, "maths"=>83, "science"=>90}

      practical = {"chemistry lab" => 20, "physics lab" => 22}

      # example14
      result = theory.merge(practical)
      # => {"english"=>70, "history"=>85, "maths"=>83, "science"=>90, "chemistry lab"=>20, "physics lab"=>22}

      # example15
      theory.merge!(practical)
      # => {"english"=>70, "history"=>85, "maths"=>83, "science"=>90, "chemistry lab"=>20, "physics lab"=>22}
    ```

6 Other useful methods
  ```ruby
    # example16
    theory.empty?                       # => false
    thoery.size                         # => 3

    {}.empty?                           # => true 

    theory.clear                        # clear the contents of a hash

    # other methods
    invert, delete_if
  ```

7 Generating Arrays from Hash and Hash from arrays 
  ```ruby
    # example17
    arr = theory.to_a         # => [["english", 70], ["history", 85], ["maths", 83], ["science", 90]]

    Hash[arr]                 # => {"english"=>70, "history"=>85, "maths"=>83, "science"=>90}

    # example18
    x = ["one", 1, "two", 2]
    Hash[x]                             # should generate error
    Hash[*x]                            # => {"one"=>1, "two"=>2}
  ```