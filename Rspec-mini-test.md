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

## Minitest

### Writing first test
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

#### Run test:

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
### Assertions AND Expectations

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

## Rspec

RSpec gives you a way to encapsulate what you’re testing via the `describe` and `context` block.
Tests are written using the `it` block

```
describe Hash do
  it "should return a blank instance" do
    expect(Hash.new).to eq({})
  end
end
```

#### Install Rspec

`gem install rspec`

#### Run test

`rspec filename_spec.rb`

Set up test state using the before and after directives. This will apply to anything in your describe block

Example
```
describe Hash do
  before do
    @hash = Hash.new({:hello => 'world'})
  end
 
  it "should return a blank instance" do
    expect(Hash.new).to eq({})
  end
 
  it "hash the correct information in a key" do
    expect(@hash[:hello]).to eq('world')
  end
end

```
There are two arguments for `before` and `after` directives– :all and :each. 
Using the :all argument, the setup will be done once before all of the tests in the block, and :each will be done before each individual test

## Stubs And Mocks

#### Stub - 
   Override methods to return hard-coded values 
   OR 
   For replacing a method with code that returns a specified result.

Example : Testing twitter login, instead of making network connection for every test run. Stub HTTP twitter API so that test will run fast and pass when you are offline.

Example code:

Use [Webmock](https://github.com/bblimke/webmock) for stubbing and setting expectations on HTTP requests in Ruby
```
stub_request(:post, "https://api.twitter.com/oauth/request_token").
  with(:headers => {'Accept'=>'*/*', 'Accept-Encoding'=>'gzip;q=1.0,deflate;q=0.6,identity;q=0.3', 'Authorization'=>/.*/, 'Content-Length'=>'0', 'User-Agent'=>'OAuth gem v0.4.7'}).
  to_return(:status => 200, :body => "oauth_token=12345678&oauth_token_secret=87654321&oauth_callback_confirmed=true", :headers => {})

```

#### Mocks -
  A stub with an assertion that the method gets called.

Example: You're testing a user registration class. After calling Save, it should call SendConfirmationEmail.

Example code:
```
class User
  def initialize(user)
    @user = user
  end

  def register
    # After register
    @user.sendConfirmationMail
  end
end

require "minitest/autorun"

describe User do
  describe "register" do
    it "should invoke sendConfirmationMail after register" do
      mock = Minitest::Mock.new
      user = User.new mock
      # mock expects:
      #              method              return    arguments
      mock.expect :sendConfirmationMail, nil

      user.register

      mock.verify
    end
  end
end
```