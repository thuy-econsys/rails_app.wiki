Run `rails generate devise_invitable:views users` 

For customizing your controllers, you will be extending **Devise::InvitationsController** which inherits from **DeviseController**:
```ruby
class UsersInvitationsController < Devise::InvitationsController

end
```

Configure your route to use your **UsersInvitationsController** in `config/routes.rb`:
```ruby
devise_for :users, :controllers => { invitations: 'users/invitations' }
```


