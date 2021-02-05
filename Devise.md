## Install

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