Just like with **Devise**, you can extend **DeviseInvitable** and override methods, mainly overriding Devise:

`rails generate devise_invitable:views users`

`devise_for :users, :controllers => { invitations: 'users/invitations' }`


