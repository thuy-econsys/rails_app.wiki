## View

Run `rails generate devise_invitable:views users` or if you want specific views, pass the the views after `-v` flag, `rails g devise_invitable:views -v registrations sessions`.
 
This invokes **DeviseInvitable::Generators::MailerViewsGenerator** which creates `invitation_instructions` _html_ and _text_ files, as well as invoking `form_for`, which generates `edit` and `new` template views.

## Controller

For customizing your controllers, you will be extending **Devise::InvitationsController** which inherits from **DeviseController**:
```ruby
class UsersInvitationsController < Devise::InvitationsController

end
```

Configure your route to use your **UsersInvitationsController** in `config/routes.rb`:
```ruby
devise_for :users, :controllers => { invitations: 'users/invitations' }
```


