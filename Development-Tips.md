Clone a local copy of the repository and use a relative path in the `Gemfile` of your project while you make changes to TaintedLove.

```ruby
gem 'tainted_love', path: '../path/to/tainted_love'
```

## Finding Where to Replace
In order to implement a replacer, you have to find what to replace. 

`Method#source_location` is very useful to figure out where a method is implemented.
```
puts method(:my_method).source_location
```

## How to Replace
There are multiple way to overwrite a method in Ruby depending on the context. 

### Instance method
TaintedLove provides an utility function for this case. The block will be invoked after the original method call. It allows to inspect argument and the return value. 
```ruby
TaintedLove.proxy_method(MyClass, :my_method) do |return_value, *args, &block|
  # ...
end
```

If `true` is passed as the 3rd argument, the original method when invoke will be the return value of the given block
```ruby
TaintedLove.proxy_method(MyClass, :my_method, true) do |return_value, *args, &block|
  "new value"
end
```

### Advanced Instance Method

`TaintedLove::Utils::Proxy` class provides more control over the behavior of the replaced method.

```ruby
proxy = TaintedLove::Utils::Proxy.new do
  def before
    # Invoked before the original method
    @arguments # call arguments
    @block     # given block
    @object    # self
  end

  # Defining `around` gives the control to skip the call to the original method
  def around
    yield # invokes the real method
    # if the around does not yield, the original method is not called    

    # after yielding, @return_value now has the return value of the original method
  end

  def after
    # Invoked after the original method
    @return_value = "something else" 
  end
end

proxy.apply('MyGem', :my_method)
```

## Test Case
When creating a unit test case, make sure to test with and without a tainted input. The base gem uses RSpec while the Ruby on Rails example app uses Minitest.

```ruby
# Expect a single report
expect(TaintedLove).to(receive(:report).once)

danger("input")
danger("input".taint)
```

In the Rails test app, there's the `assert_report` helper.
```ruby
assert_report do
  danger("input")
  danger("input".taint)
end
```