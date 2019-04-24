TaintedLove is made of 3 type of components: [replacers](#replacer), [validators](#validator) and [reporters](#reporter).

## Replacer
Replacers have to replace unsafe functions to report their usage if they consider that the input is potentially dangerous. They also have the responsibility of replacing functions where user input is coming from to make sure it is tainted.

For example, web frameworks will usually not taint the string that are coming a web request. But, we can make a replacer that will ensure user input is correctly tainted.

To implement a replacer, create a class that inherits from `TaintedLove::Replacer::Base` inside the `TaintedLove::Replacer` module. Replacers have the naming convention `Replace#{gem_name}` in order not to clash with the actual gem module or class name.

```ruby
class TaintedLove::Replacer::ReplaceMyGem < TaintedLove::Replacer::Base
  # should_replace? should return boolean value to determine if the replacer is
  # applicable in the current context of the application. In this case, we will check
  # if the constant `MyGem` is in scope. In general, you want to check if the targeted
  # library is current loaded.
  def should_replace?
    Object.const_defined?('MyGem')
  end
  
  # The replace! method will actually do the work of monkey-patching objects related to 
  # the replacer. 
  def replace! 
    # Wrap the MyGem#danger method to report a tainted argument
    TaintedLove.proxy_method(MyGem, :danger) do |return_value, *args, &block|
      if args.first.is_a?(String) && args.first.tainted?
        TaintedLove.report(
          :ReplaceMyGem,                             # Symbol of the replacer class
          args.first,                                # The tainted input
          [:rce],                                    # Tags to classify the warning
          'MyGem#danger called using tainted string' # Message to explain about the warning 
        )
      end
    end 

    TaintedLove.proxy_method(MyGem, :user_input) do |return_value, *_|
      # return_value is the value returned by the original function
      return_value.taint
    end
  end
end
```

## Validator

## Reporter



