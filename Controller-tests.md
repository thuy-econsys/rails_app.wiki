```ruby
FactoryBot.define do
  factory :user do
    sequence(:email) { |n| "user-#{n}@example.com" }
    password {"Password1"}
    account_type {0}

    trait :admin do
      account_type {1}
    end

    trait :moderator do
      account_type {2}
    end

    factory :admin, traits: [:admin] 
    factory :moderator, traits: [:moderator] 
  end
end

```


```ruby
# /spec/support/controller_macros.rb

module ControllerMacros

  def login_user
    before(:each) do
      @request.env["devise.mapping"] = Devise.mappings[:user]
      sign_in create(:user)
    end
  end

  def login_admin
    before(:each) do
      @request.env["devise.mapping"] = Devise.mappings[:admin]
      sign_in create(:admin)
    end
  end

  def login_moderator
    before(:each) do
      @request.env["devise.mapping"] = Devise.mappings[:moderator]
      sign_in create(:moderator)
    end
  end
end
```

## References
* [Controller specs | RSpec - Relish](https://relishapp.com/rspec/rspec-rails/v/4-0/docs/controller-specs)
* [How To: Test controllers with Rails (and RSpec) | Devise Wiki](https://github.com/heartcombo/devise/wiki/How-To:-Test-controllers-with-Rails-(and-RSpec))
* [Setup and test Rails 6.0 with RSpec, FactoryBot, and Devise](https://matthewhoelter.com/2019/09/12/setting-up-and-testing-rails-6.0-with-rspec-factorybot-and-devise.html)
