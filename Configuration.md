When enabling TaintedLove using `TaintedLove.enable!`, you can pass a block to modify the [Configuration](https://www.rubydoc.info/gems/tainted_love/TaintedLove/Configuration) object.

## Removing a Replacer/Validator
Remove the class object from the corresponding array.
```ruby
TaintedLove.enable! do |config|
  config.replacers -= [TaintedLove::Replacer::ReplaceFile]
  config.validators -= [TaintedLove::Validator::ErbEval]
end
```

## Hiding a tag
You can create a validator to remove warnings containing a given tag.
```ruby 
class RemoveTag << TaintedLove::Validator::Base
  def remove?(warning)
    warning.tags.include?(:lfi)
  end
end

TaintedLove.enable! do |config|
  config.validators << RemoveTag
end
```