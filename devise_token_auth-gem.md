for adding gem to already created file

add `devise_token_auth` gem to Gemfile.

add gem attribute to User:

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


