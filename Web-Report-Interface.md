When using the `FileReporter`, there's a small Sinatra application in this repository to view the warnings in a web report. It has the advantage of showing the full stack trace, combine code paths by stack trace hash and put the most recent warnings at the top.

![](https://i.imgur.com/cuK512J.png)

## How To Use

Configure the file reporter in your application

```ruby
TaintedLove.enable! do |config|
  config.reporter = TaintedLove::Reporter::FileReporter.new('/tmp/tainted_love.json')
end
```

Clone this repository
```shell
git clone https://github.com/Shopify/tainted_love.git && cd tainted_love/tools/web
```

Install dependencies

```shell
bundle
```

Start the application using the path to the JSON report
```
ruby application.rb /tmp/tainted_love.json
```

Visit http://localhost:4567
