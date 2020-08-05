## Setup

In the Gemfile: 

```ruby
group :development, :test do
  gem "factory_bot_rails"
end
```

Either in `/spec/rails_helper` or a dedicated `/spec/support/factory_bot.rb` file, within the `RSpec.configure` block: 

```ruby
RSpec.configure do |config|
  config.include FactoryBot::Syntax::Methods
end
```

With a separate setup `/spec/support/factory_bot.rb`, there needs to be a require in the `/spec/rails_helper.rb`: 

```ruby
require_relative 'support/factory_bot'
```

This facilitates invoking FactoryBot methods without having to prepend `FactoryBot.` Instead of `FactoryBot.create()` you can just use `create()` and FactoryBot is implied.   

## Define factories

Make sure to define factories either in factory file `/spec/factories.rb` or in a factories directory `/spec/factories/*.rb`.

```ruby
FactoryBot.define do
  factory :user do
    email { "someone@email.com" }
    password { "password" }
  end
end
```

Invoking `create(:user)` creates a User instance that you can test against. Adding attributes as options overrides the original attributes defined in the factory: `create(:user, password: 'notthatone')`.

To see what attributes an object has, use the `attributes_for` method by passing the object as an argument. It will return a hash of attributes. Since it's returning a hash, you can access the value of a specific attribute with square brackets:

```ruby
attributes_for(:user)         # { :email => "someone@email.com", :password => "notthatone" } 
attributes_for(:user)[:email] # "someone@email.com"
```

## `build` vs `create`

FactoryBot's **`build()`** is _instantiating_ an object, similar to Ruby's `.new`. **`create()`** _instantiates and saves_ the object to the database, similar to `.new` followed by a `.save` which is essentially a `.create`. Keep this in mind if you ever get _**rspec**_ error: 


```ruby
ActiveRecord::RecordInvalid:
        Validation failed: Email has already been taken
```

The **User** model has _uniqueness validation_ for the email attribute. If the value is hard-coded in your factory file, the tests will not even run if you try to `FactoryBot.create(:user)`. One way to get around the error is to use `sequence` to increment the FactoryBot object where `n` is the integer incrementing. Another is to utilize Faker's `unique` method.

```ruby
# /spec/factories.rb

FactoryBot.define do
  factory :user do
    name { Faker::Name.unique.name }
    sequence(:email) { |n| "email-#{n}@example.com" } # email-1@example.com, email-2@example.com, email-3@example.com...
  end
end
```

This resets the sequence between each and every test: 

```ruby
# ./spec/rails_helper.rb

RSpec.configure do |config|
  config.after do
    FactoryBot.rewind_sequences
  end
end
```

- [when does factory girl create objects in db?](https://stackoverflow.com/questions/2697365/when-does-factory-girl-create-objects-in-db/2697416#2697416)
- [Why does my test fail when I use FactoryGirl in this manner? | StackOverflow](https://stackoverflow.com/questions/12416105/why-does-my-test-fail-when-i-use-factorygirl-in-this-manner)
- [Deterministic test data with Faker, FactoryBot, and RSpec](https://island94.org/2019/11/deterministic-test-data-with-faker-factorybot-and-rspec)

## using `traits` 

### setup different users

- [factoryBot/GETTING_STARTED - Traits](https://github.com/thoughtbot/factory_bot/blob/master/GETTING_STARTED.md#traits)


## References
- [Working Effectively with Data Factories Using FactoryBot](https://semaphoreci.com/community/tutorials/working-effectively-with-data-factories-using-factorygirl)
- [faker-ruby/faker GitHub](https://github.com/faker-ruby/faker)