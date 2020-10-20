## Model 

Run `rails generate migration AddApprovedToUsers approved:boolean` to generate a migration class that will add an _**approved**_ attribute column. Inside the _**change**_ method, append `:default => false` so that Users start out as unapproved, awaiting administrator approval. 

`db/migrate/YYYYMMDDHHMMSS_add_approved_to_users.rb`
```ruby
class AddApprovedToUsers < ActiveRecord::Migration[5.2]
  def change
    add_column :users, :approved, :boolean, :default => false
  end
end
```

Time to override **Devise::Models::Authenticatable** methods: [`active_for_authentication?`](https://github.com/heartcombo/devise/blob/master/lib/devise/models/authenticatable.rb#L93), [`inactive_message`](https://github.com/heartcombo/devise/blob/master/lib/devise/models/authenticatable.rb#L97). Note that `super` is being called as your methods are _inheriting_ from the **Authenticatable** module and we're technically _adding_ functionality and not completely overriding it. 

Calling `super` in `active_for_authentication?` returns a true. But we're also checking for the condition of `approved?`. The model is _active_, returns true, only if approved. 

If `active_for_authentication?` evaluates to false and therefore the model is _inactive_, `inactive_message` is invoked. Normally the message is `:inactive` but the ternary operator overrides `super`, as `approved?` returns false, so the message is `:not_approved`. 

If at this point, your mind is blown because "How the hell is a _module_ a _superclass_?", read [their explanation](https://github.com/heartcombo/devise/blob/master/lib/devise/models/authenticatable.rb#L37-#L54).

If you're wondering why **Devise::Models::Authenticatable** is not _included_ in the User class below like the [other **devise** modules](https://github.com/heartcombo/devise/tree/master/lib/devise/models), read [this explanation](http://www.railstips.org/blog/archives/2009/05/15/include-vs-extend-in-ruby/) which breaks down _include_ and _extend_ in the context of Ruby. Might help to illuminate the purpose of `super`. A little background in understanding [class and instance variables in Ruby](http://www.railstips.org/blog/archives/2006/11/18/class-and-instance-variables-in-ruby/) as well as [class and instance methods in Ruby](http://www.railstips.org/blog/archives/2009/05/11/class-and-instance-methods-in-ruby/) might be helpful.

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

## Controller

Extend **Devise::RegistrationsController** so that we can override the **create** method. The generator generates a bunch of Devise controllers that will not be needed for this instance but informative in exposing the Devise controllers that are available, `rails generate devise:controllers users`. It's possible to generate only specific controllers with the `-c` flag followed by each controller, no commas:
```bash
rails generate devise:controllers users -c registrations
```

Also possible to just create the file that you need like by creating `app/controllers/users/registrations_controller.rb` and defining like so:
```ruby
class Users::RegistrationsController < Devise::RegistrationsController
  before_action :configure_sign_up_params, only: [:create]

  def create
      super
      AdminMailer.with(user: @user).admin_approval_email.deliver
  end

  protected

  def configure_sign_up_params
    devise_parameter_sanitizer.permit(:sign_up, keys: [:attribute])
  end
end
```

And then you will also need to override the route for registrations controller to route to your **Users::RegistrationsController**:

```ruby
  devise_for :users, :controllers => { registrations: 'users/registrations' }
```

## Mailer

`app/mailers/application_mailer.rb`
```ruby
class ApplicationMailer < ActionMailer::Base
  default from: 'someone@email.com' 
  layout 'mailer'
end
```

Note that in the `Users::RegistrationsController#create` method, the `AdminMailer` passes a key value pair `(user: @user)` to **`.with`**. This creates a `params[:user]` for the mailer action `admin_approval_email` to use, similar to how controllers have access to params.

`app/mailers/admin_mailer.rb`
```ruby
class AdminMailer < ApplicationMailer 
  def admin_approval_email
    mail(
      to: params[:user].email,
      subject: 'Welcome to my Rails App')
  end
end
```

`admin_approval_email` returns an `ActionMailer::MessageDelivery` object which is a wrapper around a `Mail::Message` object. `ActionMailer::MessageDelivery` has a `message` method for inspecting or altering the `Mail::Message` object. 

## Views

`app/views/admin_mailer/admin_approval_email.html.erb`
```html
<p>Thank you for signing up to our website.</p>

<p>The sign up was successful. However, we could not sign you in because your account is not yet activated.</p>

<p>
Respectfully,</br>
The Administrators</br>
</p>
```

Running `rails generate devise:views` generates a lot of views with views subdivided in their own directories, under `app/views/devise/`. Note that the custom mailer is located in `app/views/` which is where the views are located if you run `rails generate mailer CustomMailer` per **ActionMailer** [documentation](https://guides.rubyonrails.org/action_mailer_basics.html#walkthrough-to-generating-a-mailer). 

**NOTE:** Possibly need to keep track of this and ensure that Devise does not _override other mailer views_.

---

You will get a `translation missing: en.devise.failure.user.not_approved` alert if you don't add a proper alert to your `config/locales/devise.en.yml` file: 
```yml

en:
  devise:
...  
    failure:
...
      user:
        not_approved: "You have signed up successfully but your account has not been approved by your administrator yet."
```

- [Action Mailer Basics | Ruby on Rails Guides](https://guides.rubyonrails.org/action_mailer_basics.html)
- [Rails Mailer Tutorial](https://medium.com/@ericschwartz7/rails-mailer-tutorial-82700f6737d9)
- [How to Send Emails in Rails - a Comprehensive Tutorial| LaunchSchool](https://launchschool.com/blog/handling-emails-in-rails)
- [How To: Require admin to activate account before sign_in |  heartcombo/devise GitHub Wiki](https://github.com/heartcombo/devise/wiki/How-To:-Require-admin-to-activate-account-before-sign_in)
- [Modifying Authentication Behavior in Devise](https://chelseatroy.com/2019/04/08/modifying-authentication-behavior-in-devise/)
- [How to override and customize Devise Mailers with Rails | Hacker Noon](https://hackernoon.com/how-to-override-and-customize-devise-mailers-with-rails-bada2cf5a1e1)
- [Override Devise Mailer in Rails | Ruby in Rails - Ruby, Rails, Ruby on Rails Tutorials](https://rubyinrails.com/2019/09/16/override-devise-mailer-in-rails/)
- [Module: Devise::Models::Authenticatable](https://www.rubydoc.info/github/plataformatec/devise/master/Devise/Models/Authenticatable#)