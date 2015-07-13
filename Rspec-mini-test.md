## Why Test
  - Eliminate errors from code.
  - Catch bugs before end user do.
  - Regression
  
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

#### Callbacks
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

#### Use let and let!
  When you have to assign a variable instead of using a before block to create an instance variable, use let.
  Using `let` the variable lazy loads only when it is used the first time in the test and get cached until that specific test is finished. The value will be cached across multiple calls in the same example but not across examples.

example:

```
$count = 0
RSpec.describe "let" do
  let(:count) { $count += 1 }

  it "memoizes the value" do
    expect(count).to eq(1)
    expect(count).to eq(1)
  end

  it "is not cached across examples" do
    expect(count).to eq(2)
  end
end
```

Use let! if you want to define the variable when the block is defined. It is called in a `before` hook

example: 

```
$count = 0
RSpec.describe "let!" do
  invocation_order = []

  let!(:count) do
    invocation_order << :let!
    $count += 1
  end

  it "calls the helper method in a before hook" do
    invocation_order << :example
    expect(invocation_order).to eq([:let!, :example])
    expect(count).to eq(1)
  end
end
```
Here an example of what let actually is.

```
let(:foo) { Foo.new }

# is very nearly equivalent to this:
def foo
  @foo ||= Foo.new
end
```

#### Use contexts

Contexts are a powerful method to make your tests clear and well organized. In the long term this practice will keep tests easy to read.

Example: 

Bad: 
```
it 'has 200 status code if logged in' do
  expect(response).to respond_with 200
end
it 'has 401 status code if not logged in' do
  expect(response).to respond_with 401
end
```

Good:
```
context 'when logged in' do
  it { is_expected.to respond_with 200 }
end
context 'when logged out' do
  it { is_expected.to respond_with 401 }
end
```
#### Use Subject

If you have several tests related to the same subject use subject{} to DRY them up.

example:

Bad
```
describe Card do
  describe "#new" do
    describe "Two of Hearts" do
      it "has a value of 2" do
        card = Card.new("2H")
        card.value.should equal(2)
      end
    end
 
    describe "King of Clubs" do
      it "has a value of 13" do
        card = Card.new("KC")
        card.value.should equal(13)
      end
    end
 
    describe "Queen of Clubs" do
      it "has a value of 12" do
        card = Card.new("QC")
        card.value.should equal(12)
      end
    end
  end
end
```
Good:
```
describe Card do
  subject do
    Card.new(card_type)
  end
  
  describe "#value" do  
    context "Two of Hearts" do
      let(:card_type) { "2H" }
      its(:value) { should == 2 }
    end
  
    describe "Face Cards" do  
    
      context "King of Clubs" do
        let(:card_type) { "KC" }
        its(:value) { should == 13 }
      end
  
      context "Queen of Clubs" do
        let(:card_type) { "QC" }
        its(:value) { should == 12 }
      end
   end
end
```

`its` blocks allow you to test methods on the subject that return a simple value. https://github.com/rspec/rspec-its

## Factory Girl
  A library for setting up Ruby objects as test data. 

#### Install

`gem "factory_girl", "~> 4.0"`

#### Configure test suite

```
# rspec
RSpec.configure do |config|
  config.include FactoryGirl::Syntax::Methods
end

# minitest
class MiniTest::Unit::TestCase
  include FactoryGirl::Syntax::Methods
end
```

#### Defining factories

```
# This will guess the User class
FactoryGirl.define do
  factory :user do
    first_name "John"
    last_name  "Doe"
    admin false
  end

  # This will use the User class (Admin would have been guessed)
  factory :admin, class: User do
    first_name "Admin"
    last_name  "User"
    admin      true
  end
end
```
Each factory has a name and a set of attributes. The name is used to guess the class of the object by default, but it's possible to explicitly specify it:

#### Lazy Attributes

Some attributes will need values assigned each time an instance is generated. These "lazy" attributes can be added by passing a block instead of a parameter.

example:

```
factory :user do
  # ...
  activation_code { User.generate_activation_code }
  date_of_birth   { 21.years.ago }
end
```

For more info about Factory Girl, visit http://www.rubydoc.info/gems/factory_girl/file/GETTING_STARTED.md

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

## Exercise 

Write tests/specs for `Cows and bulls` game