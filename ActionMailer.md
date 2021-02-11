## letter_opener gem

For previewing mailers locally in the browser and check if you have mostly wired everything up correctly.

Add gem to your development group in your **Gemfile** and then run `bundle install`. Then go into `config/environments/development.rb` and configure the development settings: 
```ruby
config.action_mailer.delivery_method = :letter_opener
config.action_mailer.perform_deliveries = true
```
- [Letter Opener - Preview mailer in the browser instead of sending. | ryanb/letter_opener GitHub](https://github.com/ryanb/letter_opener)

## ActionMailer::Preview

Create a class inside the `spec/mailers/previews/` directory that inherits from **ActionMailer::Preview** and define a method to invoke _mailer_'s _mailer action_. In this case, it's **ExampleMailer** and `welcome_email`, respectively:

```ruby
class ExampleMailerPreview < ActionMailer::Preview
  def welcome_email_preview
    ExampleMailer.with( user: User.first ).welcome_email
  end
end
``` 

The default directory of **ActionMailer::Preview** is **test/mailers/previews/**. But if you're not using the MiniTest suite, it's possible to redirect to **spec/mailers/previews/** in the `config/application.rb`:
```ruby
config.action_mailer.preview_path = "#{Rails.root}/spec/mailers/previews"
```

Now you should be able to go to `http://localhost:3000/rails/mailers/example_mailer/welcome_email_preview` to see a preview of your email and change it as needed. 


- [Action Mailer Basics - Previewing Emails](https://guides.rubyonrails.org/action_mailer_basics.html#previewing-emails)

# Customizing

```bash
app/mailers/
├── admin_mailer.rb
└── application_mailer.rb
```


```ruby
class ApplicationMailer < ActionMailer::Base
  default from: 'someone@email.com' 
  layout 'mailer'
end
```

In the **Users::RegistrationsController#create** method, the `AdminMailer` passes a key value pair `(user: @user)` to **`.with`**, which creates a **`params[:user]`** for the mailer action `admin_approval_email` to use, similar to how controllers have access to _params_.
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

```bash
app/views/admin_mailer/
├── admin_approval_email.html.erb
└── admin_approval_email.text.erb
```

```html
<p>Thank you for signing up to our website, <%= params[:user].full_name %>.</p>

<p>The sign up was successful. However, we could not sign you in because your account is not yet activated.</p>

<p>
Respectfully,</br>
The Administrators</br>
</p>
```

It's possible to also use **`params[:user]`** here to access the user object.

Running `rails generate devise:views` generates a lot of views with views subdivided in their own directories, under `app/views/devise/`, including a _devise/mailer_ subdirectory. Note that the custom mailer is located in `app/views/` which is where the views are located if you run `rails generate mailer CustomMailer` per **ActionMailer** [documentation](https://guides.rubyonrails.org/action_mailer_basics.html#walkthrough-to-generating-a-mailer). 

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
        not_approved: "Your account has not been approved by your administrator yet."
```

- [Action Mailer Basics | Ruby on Rails Guides](https://guides.rubyonrails.org/action_mailer_basics.html)
- [Rails Mailer Tutorial](https://medium.com/@ericschwartz7/rails-mailer-tutorial-82700f6737d9)
- [How to Send Emails in Rails - a Comprehensive Tutorial| LaunchSchool](https://launchschool.com/blog/handling-emails-in-rails)
- [How To: Require admin to activate account before sign_in |  heartcombo/devise GitHub Wiki](https://github.com/heartcombo/devise/wiki/How-To:-Require-admin-to-activate-account-before-sign_in)
- [Modifying Authentication Behavior in Devise](https://chelseatroy.com/2019/04/08/modifying-authentication-behavior-in-devise/)
- [How to override and customize Devise Mailers with Rails | Hacker Noon](https://hackernoon.com/how-to-override-and-customize-devise-mailers-with-rails-bada2cf5a1e1)
- [Override Devise Mailer in Rails | Ruby in Rails - Ruby, Rails, Ruby on Rails Tutorials](https://rubyinrails.com/2019/09/16/override-devise-mailer-in-rails/)
- [Module: Devise::Models::Authenticatable](https://www.rubydoc.info/github/plataformatec/devise/master/Devise/Models/Authenticatable#)