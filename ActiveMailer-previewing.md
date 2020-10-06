## letter_opener gem

For previewing mailers locally in the browser and check if you have mostly wired everything up correctly.

Add gem to your development group in your **Gemfile** and then run `bundle install`. Then go into `config/environments/development.rb` and configure the development settings: 
```ruby
config.action_mailer.delivery_method = :letter_opener
config.action_mailer.perform_deliveries = true
```
- [Letter Opener - Preview mailer in the browser instead of sending. | ryanb/letter_opener GitHub](https://github.com/ryanb/letter_opener)

## ActionMailer::Preview

Create a class inside the `spec/mailers/previews/` directory that inherits from **ActionMailer::Preview** and define a method to evoke _mailer_'s _mailer action_. In this case, it's **ExampleMailer** and `welcome_email`, respectively:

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