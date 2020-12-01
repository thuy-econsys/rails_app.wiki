Rails **_translate_** helper method
```ruby
flash[:notice] = I18n.t(:org_id_required)
```

vs 

```ruby 
set_flash_message!(:notice, org_id_required)
```

`config/locales/en.yml`
```yaml
en:
  org_id_required: 'An organization ID is required.'
```


## References

- [Rails Internationalization (I18n) API | Ruby on Rails Guides](https://guides.rubyonrails.org/i18n.html)