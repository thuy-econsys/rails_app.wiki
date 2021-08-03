for adding gem to already created file

add `devise_token_auth` gem to Gemfile.

# Model

add tokens attribute to User:

```ruby
rails g migration AddDeviseTokenAuthToUsers tokens:json
```

if `provider` and `uid` attribute not already added: 
```ruby
rails g migration AddAuthColumnsToUsers uid:string provider:string
```

in the migration table, add indices to `uid` and `provider`:
```ruby
class AddAuthColumnsToUsers < ActiveRecord::Migration[5.2]
  def change
    add_column :users, :provider, :string,   null: false, default: "email"
    add_column :users, :uid, :string,        null: false, default: ""

    add_index :users, [:uid, :provider],     unique: true
  end
end
```

be aware of the fact that Devise Auth Token depends on Devise Confirmable

in the User model, be sure to include Rails Concern `DeviseTokenAuth` inside the User class and extend the Devise Models so that you can access Devise Modules.

`app/models/user.rb`
```ruby
class User < ActiveRecord::Base
  extend Devise::Models # to access Devise 
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :trackable, :validatable
  include DeviseTokenAuth::Concerns::User
end
```

# Controller

add concern to the base `ApplicationController` to allow access to authentication controller methods as well as an `after_action` that allows for auth token to be changed after each request: 
```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  include DeviseTokenAuth::Concerns::SetUserByToken
end
```

# CORS

add gem `gem 'rack-cors', :require => 'rack/cors'` to Gemfile.

configure how API will be able to handle Cross-Origin Resource Sharing (CORS):
```ruby
Rails.application.config.middleware.insert_before 0, Rack::Cors do 
  allow do
    origins 'http://localhost:3000'
    # limit to just authorize passthru and/or callback?
    resource '*',
      headers: :any,
      expose: ['access-token', 'expiry', 'token-type', 'uid', 'client'],
      methods: [:get, :post]
  end
end
```

[Cross Origin Requests (CORS) | devise-token-auth Documentation](https://devise-token-auth.gitbook.io/devise-token-auth/config/cors)

## References
- [Authentication API with Rails 6.0 and Device Token Auth Gem](https://medium.com/@tunbosunogunlana1/authentication-api-with-rails-6-0-and-device-token-auth-gem-39ca1ad0520e) with RSpec!
