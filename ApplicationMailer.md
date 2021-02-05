# Mailer


`app/controllers/users/registrations_controller.rb`
```ruby
...

# POST /resource
  def create
    super
    if @user.errors.empty?
      AdminMailer.with(user: @user).admin_approval_email.deliver
    end
  end

...
  protected

  def after_inactive_sign_up_path_for(resource)
    new_user_session_path
  end
end
```

`app/mailers/application_mailer.rb`
```ruby
class ApplicationMailer < ActionMailer::Base
  default from: '$MG_USERNAME' 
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

`app/views/admin_mailer/admin_approval_email.html.erb`
```html
<h1><%= params[:user].email %> is awaiting admin approval</h1>

<p>An administrator can approve this registration by visiting the website and editing the user</p>
```

[Rails Mailer Tutorial](https://medium.com/@ericschwartz7/rails-mailer-tutorial-82700f6737d9)