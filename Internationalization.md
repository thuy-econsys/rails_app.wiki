Rails **_translate_** helper method:
```ruby
flash[:notice] = I18n.t(:signed_up, scope: [:devise, :registrations])
```

vs 

Devise method which is essentially a wrapper for Rails method above: 
```ruby 
set_flash_message!(:notice, :signed_up)
```

`config/locales/devise.en.yml`
```yaml
en:
  devise:
    registrations:
      signed_up: "Welcome! You have signed up successfully."
```

---

A `translation missing: en.devise.failure.user.not_approved` alert will be generated if you don't add a proper alert to your `config/locales/devise.en.yml` file. Note the nesting of the yaml file in relation to the alert about the missing translation: 
```yml

en:
  devise:
...  
    failure:
...
      user:
        not_approved: "Your account has not been approved by your administrator yet."
```

## References

- [Rails Internationalization (I18n) API | Ruby on Rails Guides](https://guides.rubyonrails.org/i18n.html)
- [Method: DeviseController#set_flash_message | Documentation for Devise](https://www.rubydoc.info/gems/devise/DeviseController:set_flash_message)
- [devise custom flash message | Stackoverflow](https://stackoverflow.com/questions/6010407/devise-custom-flash-message/6010594)
- [How to Use Flash Messages in Rails | RubyGuides](https://www.rubyguides.com/2019/11/rails-flash-messages/)