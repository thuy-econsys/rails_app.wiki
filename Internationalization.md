Rails **_translate_** helper method
```ruby
flash[:notice] = I18n.t(:org_id_required, scope: [:devise, :registrations])
```

vs 

Devise method 
```ruby 
set_flash_message!(:notice, org_id_required)
```

`config/locales/devise.en.yml`
```yaml
en:
  devise:
    registrations:
      org_id_required: 'An organization ID is required.'
```


## References

- [Rails Internationalization (I18n) API | Ruby on Rails Guides](https://guides.rubyonrails.org/i18n.html)
- [Method: DeviseController#set_flash_message | Documentation for Devise](https://www.rubydoc.info/gems/devise/DeviseController:set_flash_message)