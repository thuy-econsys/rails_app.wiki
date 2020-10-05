Install `devise_invitable` gem and run `bundle install`.

Run `rails generate devise_invitable:install` to insert DeviseInvitable configurations into the Devise configuration file as well as create a **yaml** internationalization file for DeviseInvitable.

Run `rails generate devise_invitable User` to auto-generate a **DeviseInvitable** User model and migration file to add DeviseInvitable to User model. 

Or, manually spin up your own migration and add the `:invitable` flag to your User model devise modules because that's what the generator basically does. 

```bash
rails g migration AddColumnsToUsers invitation_token:string:uniq invitation_created_at:datetime invitation_sent_at:datetime invitation_accepted_at:datetime invitation_limit:integer invited_by_id:integer invited_by_type:string
```

...should give you a migration file to run `rails db:migrate` and update your schema: 

```ruby
class AddColumnsToUsers < ActiveRecord::Migration[5.2]
  def change
    add_column :users, :invitation_token, :string
    add_column :users, :invitation_created_at, :datetime
    add_column :users, :invitation_sent_at, :datetime
    add_column :users, :invitation_accepted_at, :datetime
    add_column :users, :invitation_limit, :integer
    add_column :users, :invited_by_id, :integer
    add_column :users, :invited_by_type, :string
    add_index :users, :invitation_token, unique: true
  end
end
```

Here are the routes created for DeviseInvitable: 
```bash
                  Prefix Verb   URI Pattern                        Controller#Action
cancel_user_registration GET    /users/cancel(.:format)            devise_invitable/registrations#cancel
   new_user_registration GET    /users/sign_up(.:format)           devise_invitable/registrations#new
  edit_user_registration GET    /users/edit(.:format)              devise_invitable/registrations#edit
       user_registration PATCH  /users(.:format)                   devise_invitable/registrations#update
                         PUT    /users(.:format)                   devise_invitable/registrations#update
                         DELETE /users(.:format)                   devise_invitable/registrations#destroy
                         POST   /users(.:format)                   devise_invitable/registrations#create

  accept_user_invitation GET    /users/invitation/accept(.:format) devise/invitations#edit
  remove_user_invitation GET    /users/invitation/remove(.:format) devise/invitations#destroy

     new_user_invitation GET    /users/invitation/new(.:format)    devise/invitations#new
         user_invitation PATCH  /users/invitation(.:format)        devise/invitations#update
                         PUT    /users/invitation(.:format)        devise/invitations#update
                         POST   /users/invitation(.:format)        devise/invitations#create
```
