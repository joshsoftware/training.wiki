## Why Test
  - Catch bugs
  
## Testing Type
  - Manual
  - Automate

## Manual testing
  - check expected output manually

## Why Automate testing
  - Testing is Boring and Tedious tasks. Write code to do it for you.
  - Do not break code in future
  
## Two framework for testing ruby code
- Minitest (default)
- Rspec 

## Writing first test
  blog.rb
```
class Blog
  def title
    "First post"
  end
end
```

 blog_test.rb

```
require 'minitest/autorun'
require './blog'

class TestBlog < Minitest::Test

  def setup
    @blog = Blog.new
  end

  def test_title_is_first_post
    assert_equal "First post", @blog.title
  end
end
```

Run test:

`ruby blog_test.rb`

### Rspec Style

```
require 'minitest/autorun'
require './blog'

describe Blog do
  before do
    @blog = Blog.new
  end

  describe "#title" do
    it "returns the title of the blog" do
      @blog.title.must_equal "First post"
    end
  end
end
```
## Assertions AND Expectations

<table>
  <thead>
    <th>ASSERTION</th>
    <th>EXPECTATION</th>
  </thead>
  <tbody>
    <tr>
      <td>assert_equal</td>
      <td>must_equal</td>
    </tr>  
    <tr>
      <td>assert_instance_of</td>
      <td>must_be_instance_of</td>
    <tr>
      <td>assert_nil</td>
      <td>must_be_nil</td>
    </tr>
    <tr>
      <td>assert_raises</td>
      <td>must_raise</td>
    </tr>
   </tbody>
</table>

check complete list of [assertions](http://docs.seattlerb.org/minitest/Minitest/Assertions.html) and [expectations](http://docs.seattlerb.org/minitest/Minitest/Expectations.html).
