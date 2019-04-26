In this guide, we will use the [RailsGoat](https://github.com/OWASP/railsgoat) vulnerable Ruby on Rails app from OWASP to showcase how to use TaintedLove to find its vulnerabilities at runtime.

## Setup

First, clone the repository
```shell
git clone https://github.com/OWASP/railsgoat.git && cd railsgoat
```

Add the TaintedLove gem to the `Gemfile`
```
echo "gem 'tainted_love'" >> Gemfile
```

Install the gems using Bundler
```shell
bundle install
```

Add a new file in `config/initializers/tainted_love.rb` to enable TaintedLove when the Rails app starts
```shell
echo 'TaintedLove.enable!' > config/initializers/tainted_love.rb
```

RailsGoat requires to run this command to setup the database:
```
rails db:setup
```

Start the application server and open a browser at [http://localhost:3000](http://localhost:3000)
```shell
rails server
```

## Finding Bugs
### XSS
Create an account on [http://localhost:3000/signup](http://localhost:3000/signup). In this example, the user is named John Doe.

Once logged in, TaintedLove will report a potential XSS in the console of the server.
```
[!] TaintedLove
12d39832 Tainted string is html_safe [xss]
Tainted input: "John"
./app/views/layouts/shared/_header.html.erb:31 in _app_views_layouts_shared__header_html_erb___2706686393474796680_70177092026700
| 29	          -->
| 30	          Welcome, <%= current_user.first_name.html_safe %>
| 31	       </li>
/Users/becojo/.gem/ruby/2.6.2/gems/tainted_love-0.1.4/lib/tainted_love/replacer/replace_object.rb:18 in send
/Users/becojo/.gem/ruby/2.6.2/gems/actionview-5.1.7/lib/action_view/template.rb:157 in block in render
/Users/becojo/.gem/ruby/2.6.2/gems/activesupport-5.1.7/lib/active_support/notifications.rb:168 in instrument
/Users/becojo/.gem/ruby/2.6.2/gems/actionview-5.1.7/lib/action_view/template.rb:352 in instrument_render_template
```
- `12d39832` is the stack trace hash. It's a unique value that identifies the code path where the warning is raised
- `[xss]` is a tag related to the warning. In this case, this is a potential XSS.
- `Tainted input: "John"` is the value of the tainted input that ended up in an unsafe function. 

In this case, there's a stored XSS where a payload can be put in the first name field.

## SQLi
Let's go into the account settings (it's under the dropdown on the top right corner of the page) http://localhost:3001/users/8/account_settings

Change some of the value and submit the form.

```
[!] TaintedLove
d9e13ed1 Model.where using tainted string [sqli]
Tainted input: "id = '8'"
/Users/becojo/.gem/ruby/2.6.2/gems/activerecord-5.1.7/lib/active_record/querying.rb:10 in where
./app/controllers/users_controller.rb:29 in update
| 27
| 28	    user = User.where("id = '#{params[:user][:id]}'")[0]
| 29
/Users/becojo/.gem/ruby/2.6.2/gems/actionpack-5.1.7/lib/action_controller/metal/basic_implicit_render.rb:4 in send_action
/Users/becojo/.gem/ruby/2.6.2/gems/actionpack-5.1.7/lib/abstract_controller/base.rb:186 in process_action
/Users/becojo/.gem/ruby/2.6.2/gems/actionpack-5.1.7/lib/action_controller/metal/rendering.rb:30 in process_action
```

Here, the tainted input is `"id = '8'"` that ended into the `where` method of a model. The tainted input `params[:user][:id]` was interpolated directly into the query string instead of using a parameter.

---

There are many other vulnerabilities in RailsGoat. Can you find them using TaintedLove?