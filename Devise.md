## Install

Install Devise. The following command generates Devise configuration files `config/initializers/devise.rb` and `config/locales/devise.en.yml`. 

possible [unresolved issue with Spring](https://github.com/rails/spring/issues/396) when trying to install Devise as it hangs on Spring and never completes. hacky way was to remove Spring from Gemfile while installing Devise and then adding it back afterwards. 

```bash
rails generate devise:install
```

Generate a Devise Migration file to create your User table with email and password attributes, as well as other columns for some optional Devise modules. Migrate the files after perusing the file and uncommenting the modules that you want to use:
```bash
rails generate devise user
rails db:migrate
```

## Customize Views

To expose some views for authenticating your users, run `rails generate devise:views` which invokes **Devise::Generators::SharedViewsGenerator** and generates these view directories: 

```bash
app/views/devise/
├── confirmations
│   └── new.html.erb
├── passwords
│   ├── edit.html.erb
│   └── new.html.erb
├── registrations
│   ├── edit.html.erb
│   └── new.html.erb
├── sessions
│   └── new.html.erb
├── shared
│   └── _links.html.erb
└── unlocks
    └── new.html.erb
```

But if you only want to customize certain views, you can pass them as options after the `-v` flag. For basic authentication, **registrations/new.html.erb**  is the template for _signing up_ users; **registrations/edit.html.erb**, the template for updating user registration data; **sessions/new.html.erb**, the template for _signing in_ users. 
```bash
rails generate devise:views -v registrations sessions
```

## Customize Controllers

Similar to the views, there's also a generator for exposing the controllers for customization. Running `rails generate devise:controllers` invokes **Devise::Generators::ControllersGenerator**, which generates the following controllers:
```bash
app/controllers/
├── application_controller.rb
├── concerns
└── users
    ├── confirmations_controller.rb
    ├── omniauth_callbacks_controller.rb
    ├── passwords_controller.rb
    ├── registrations_controller.rb
    ├── sessions_controller.rb
    └── unlocks_controller.rb
```

If you only want to expose specific controllers, pass them after the `-c` flag, no comma separation
```bash
rails generate devise:controllers -c registrations
```

Methods are included but commented out. If at this point, you're scratching your head about what `super` is in all the controllers, perhaps understand how [inheritance](https://launchschool.com/books/oo_ruby/read/inheritance) works in Ruby, first, before trying to override any Devise methods.

Make sure to also direct the router to use your custom controller: 

```ruby
devise_for :users, path: "account", :controllers => { registrations: 'users/registrations' }
```
Note that path is set to _account_ allowing for there to be a separate User Controller route for Administrators to be able to update from a Dashboard page, to avoid any conflict with Users updating their own accounts. 

At the top level of the controllers directory is **ApplicationController**, which Devise controllers inherit from. Here is where [strong_params](https://github.com/heartcombo/devise#strong-parameters) will be configured for the controllers. Note that there are default permitted parameters that do not need to be added to the whitelist, like email and password. And since `:sign_in` already has the permitted parameters that it needs, no need to adjust here:

```ruby
class ApplicationController < ActionController::Base
  before_action :authenticate_user!
  before_action :configure_permitted_parameters, if: :devise_controller?
  
  protected
  
  def configure_permitted_parameters
    added_attrs = [:full_name, :phone, :account_type]
    devise_parameter_sanitizer.permit(:sign_up, keys: added_attrs)
    devise_parameter_sanitizer.permit(:account_update, keys: added_attrs)
  end
end
```

# Customizing

## Model 

Run `rails generate migration AddApprovedToUsers approved:boolean` to generate a migration class that will add an _**approved**_ attribute column. Inside the _**change**_ method, append `:default => false` so that Users start out as unapproved, awaiting administrator approval. 

`db/migrate/YYYYMMDDHHMMSS_add_approved_to_users.rb`
```ruby
class AddApprovedToUsers < ActiveRecord::Migration[5.2]
  def change
    add_column :users, :approved, :boolean, :default => false, :null => false
  end
end
```

Time to override **Devise::Models::Authenticatable** methods: [`active_for_authentication?`](https://github.com/heartcombo/devise/blob/master/lib/devise/models/authenticatable.rb#L93), [`inactive_message`](https://github.com/heartcombo/devise/blob/master/lib/devise/models/authenticatable.rb#L97):

`app/models/user.rb`
```ruby
class User < ApplicationRecord
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable
  devise :database_authenticatable, :registerable, 
         :recoverable, :rememberable, :validatable, :trackable
...

  def active_for_authentication? 
    super && approved? 
  end 
  
  def inactive_message 
    approved? ? super : :not_approved
  end
end
```

Note that `super` is being called as your methods are _inheriting_ from the **Authenticatable** module and we're technically _adding_ functionality and not completely overriding it. Calling `super` in `active_for_authentication?` returns a true. But we're also checking for the condition of `approved?`. The model is _active_, returns true, only if approved. If `active_for_authentication?` evaluates to false and therefore the model is _inactive_, `inactive_message` is invoked. Normally the message is `:inactive` but the ternary operator overrides `super`, as `approved?` returns false, so the message is `:not_approved`. 

If at this point, your mind is blown because "How the hell is a _module_ a _superclass_?", read [their explanation](https://github.com/heartcombo/devise/blob/master/lib/devise/models/authenticatable.rb#L37-#L54).

If you're wondering why **Devise::Models::Authenticatable** is not _included_ in the User class below like the [other **devise** modules](https://github.com/heartcombo/devise/tree/master/lib/devise/models), read [this explanation](http://www.railstips.org/blog/archives/2009/05/15/include-vs-extend-in-ruby/) which breaks down _include_ and _extend_ in the context of Ruby. Might help to illuminate the purpose of `super`. A little background in understanding [class and instance variables in Ruby](http://www.railstips.org/blog/archives/2006/11/18/class-and-instance-variables-in-ruby/) as well as [class and instance methods in Ruby](http://www.railstips.org/blog/archives/2009/05/11/class-and-instance-methods-in-ruby/) might be helpful.

## Controller

Extend **Devise::RegistrationsController** so that we can override the **create** method by running, `rails generate devise:controllers users`. It's possible to generate only specific controllers with the `-c` flag followed by each controller, no commas:
```bash
rails generate devise:controllers users -c registrations
```

Also possible to just create the file that you need like by creating `app/controllers/users/registrations_controller.rb` and defining like so:
```ruby
class Users::RegistrationsController < Devise::RegistrationsController

  def create
    super

    if @user.errors.empty?
      AdminMailer.with(user: @user).admin_approval_email.deliver
    end
  end
end
```

The error check is to make sure email is only sent out for successful signups.

And then you will also need to override the route for registrations controller to route to your **Users::RegistrationsController**:

```ruby
  devise_for :users, :controllers => { registrations: 'users/registrations' }
```