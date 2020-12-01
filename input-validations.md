## Devise

`validates_format_of` is used by Devise for validations in their codebase but opt for **custom validations** instead as the former validates every time a user is updated, causing failures such as presence validations for fields that do not exist in _**edit** views_ that are needed for _**new** views_. In addition, **custom validations** allow for data that were valid prior to an implementation of new validations to pass as validations only occur at the point of signup/registration. Sessions will not be affected and users should still be able to sign-in after a change in password validation.

Devise **validatable** has configurations in **config/initializers/devise.rb** to validate password length and email format. 

## RegEx

email
```ruby
/\A(([a-z0-9][\w\.\-]{0,62}[a-z0-9])@(([a-z0-9][a-z0-9\-]{0,62}[a-z0-9]\.){1,8})([a-z]{2,63}))\z/i
```

password
```ruby
/\A(?=.*?[A-Z])(?=.*?[a-z])(?=.*?[0-9])(?=.*?[#?!@$%^&*-]).*\z/
```

phone
```ruby
/\A[+]?[1]?[ \.\-]?([\(]?([0-9]{3})[\)]?[ \.\-]?([0-9]{3})[ \-\.]?([0-9]{4})[ ]?(;|#|x|extension|ext)?[ ]?([0-9]{0,6}))\z/i
```