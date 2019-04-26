Tainting an object in Ruby is done using the `.taint` method on any object. This is the principal mechanism TaintedLove uses to track user input. To check if an object is tainted, use the `.tainted?` method. 

Ruby will taint a few values by default:
- Values from environment variable: `ENV['PATH']` 
- String coming from files: `File.read('anything')`
- Arguments of the program: `ARGV[0]`

Sometimes, the values that are tainted by default by Ruby don't need to be. To remove the taint, use the `.untaint` method.

Once a string is tainted, all the string it will touches in the feature will also be tainted. This includes string concatenation, sub strings, format strings, etc.

```
hello = "hello".taint
(hello + "world").tainted? # => true
("world" + hello).tainted? # => true
"#{hello} world".tainted?  # => true
[hello, "world"].join.tainted? # => true
hello[0..1].tainted? # => true
hello[/[a-z]{1}/].tainted? #=> true
```

Frozen objects cannot be modified and that includes tainting. This also means integers, floats, symbols, booleans, the keys of a hash cannot be tainted.