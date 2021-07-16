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
t.string :provider, 
    t.string :uid, 

    add_index :users, [:uid, :provider],     unique: true
  end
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

