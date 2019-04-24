Tainting an object in Ruby is done using the `.taint` method on any object. This is the principal mechanism TaintedLove uses to track user input. To check if an object is tainted, use the `.tainted?` method. 

Ruby will taint a few values by default:
- Values from environment variable: `ENV['PATH']` 
- String coming from files: `File.read('anything')`
- Arguments of the program: `ARGV[0]`

Sometimes, the values that are tainted by default by Ruby don't need to be. To remove the taint, use the `.untaint` method.

There's a small caveat: frozen objects cannot be modified and that includes tainting.