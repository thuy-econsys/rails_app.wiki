# brain dump...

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

Time to override **Devise::Models::Authenticatable** methods. Note that in order to override, `super` also needs to be called as your methods are inheriting from the **Authenticatable** module. Calling `super` in `active_for_authentication?` returns a true. But we're overriding that  and also checking for the condition of `approved?`. The model is _active_, returns true, only if approved. 

If `active_for_authentication?` evaluates to false and therefore the model is _inactive_, `inactive_message` is invoked. Normally the message is `:inactive` but the ternary operator overrides `super` as `approved?` returns false so the message is `:not_approved`. 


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

Extend **Devise::RegistrationsController** so that we can override the **create** method. The generator generates a bunch of Devise controllers that will not be needed for this instance but informative in exposing the Devise controllers that are available, `rails generate devise:controllers users`. Also possible to just create the file that you need like so:  

`app/controllers/users/registrations_controller.rb`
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

Note that in the overridden `Users::RegistrationsController#create` method, the `AdminMailer` passes a key value pair `(user: @user)` to `with`. This creates a `params[:user]` for the mailer action `admin_approval_email` to use, similar to how controllers have access to params.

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
<h1><%= @user.email %> is awaiting admin approval</h1>

<p>An administrator can approve this registration by visiting the website and editing the user</p>
```

```ruby
def send_simple_message
	RestClient.post "https://api:YOUR_API_KEY"\
	"@api.mailgun.net/v3/YOUR_DOMAIN_NAME/messages",
	:from => "Excited User <mailgun@YOUR_DOMAIN_NAME>"
	:to => "bar@example.com, YOU@YOUR_DOMAIN_NAME",
	:subject => "Hello",
	:text => "Testing some Mailgun awesomness!"
end

curl -s --user 'api:$MAILGUN_API_KEY' \
    https://api.mailgun.net/v3/$MAILGUN_DOMAIN/messages \
    -F from='thuy <mailgun@$MAILGUN_DOMAIN>' \
    -F to=thuy@thuy.life \
    -F subject='Hello to me' \
    -F text='Testing Mailgun...'


# SMTP settings for mailgun
ActionMailer::Base.smtp_settings = {
  :port           => 587,
  :address        => "smtp.mailgun.org",
  :domain         => ENV['$MAILGUN_DOMAIN'],
  :user_name      => ENV['$MAILGUN_USERNAME'],
  :password       => ENV['$MAILGUN_PASSWORD'],
  :authentication => :plain,
}
```

- [Action Mailer Basics | Ruby on Rails Guides](https://guides.rubyonrails.org/action_mailer_basics.html)
- [Rails Mailer Tutorial](https://medium.com/@ericschwartz7/rails-mailer-tutorial-82700f6737d9)
- [How to Send Emails in Rails - a Comprehensive Tutorial| LaunchSchool](https://launchschool.com/blog/handling-emails-in-rails)
- [How To: Require admin to activate account before sign_in |  heartcombo/devise GitHub Wiki](https://github.com/heartcombo/devise/wiki/How-To:-Require-admin-to-activate-account-before-sign_in)
- [Modifying Authentication Behavior in Devise](https://chelseatroy.com/2019/04/08/modifying-authentication-behavior-in-devise/)
- [Module: Devise::Models::Authenticatable](https://www.rubydoc.info/github/plataformatec/devise/master/Devise/Models/Authenticatable#)