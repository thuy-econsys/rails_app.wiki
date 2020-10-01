### Define FactoryBot User

Use FactoryBot's `trait` to [setup different users](https://github.com/EconSys/ta-planning-tool/wiki/FactoryBot#setup-different-users-using-factorybot-trait).

```ruby
FactoryBot.define do
  factory :user, class: User do
    sequence(:email) { |n| "user-#{n}@example.com" }
    password {"Password1"}
    password_confirmation {"#{password}"}
    account_type {:author}

    trait :admin_user do
      account_type {:admin}
    end

    trait :moderator_user do
      account_type {:moderator}
    end

    factory :admin_user, traits: [:admin_user] 
    factory :moderator_user, traits: [:moderator_user] 
  end
end

```

### Define helper methods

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
      @request.env["devise.mapping"] = Devise.mappings[:admin_user]
      sign_in create(:admin_user)
    end
  end

  def login_moderator
    before(:each) do
      @request.env["devise.mapping"] = Devise.mappings[:moderator_user]
      sign_in create(:moderator_user)
    end
  end
end
```

### Include and require files 

```ruby
# /spec/rails_helper.rb
require 'spec_helper'
ENV['RAILS_ENV'] ||= 'test'
# ...

require 'rspec/rails'
# ...

require 'support/controller_macros'

RSpec.configure do |config| 
  # ...

  config.include Devise::Test::ControllerHelpers, :type => :controller
  config.include FactoryBot::Syntax::Methods
  config.extend ControllerMacros, :type => :controller
end

```

### Use the ControllerMacros methods to test code

```ruby
# /spec/controllers/articles_controller_spec.rb
require 'rails_helper'

RSpec.describe ArticlesController, type: :controller do 

  let(:valid_attributes) {
    {  
      :title => "Title",
      :content => "Lorem ipsum..."
    }
  }

  describe "GET index" do
    context "when user logged in" do
      login_user # ControllerMacros module method

      it "can view all articles" do
        get :index
        expect(response).to be_successful
      end
      it "can not delete articles" do
        Article.create!(valid_attributes)
        expect {
          delete :destroy, params: {
            :id => @article.to_param
          }
        }.to change{ Article.count }.by(0)        
      end 
    end

    context "when admin logged in" do
      login_admin # ControllerMacros module method

      it "can view all articles" do
        get :index
        expect(response).to be_successful
      end
      it "can delete articles" do
        Article.create!(valid_attributes)
        expect {
          delete :destroy, params: {
            :id => @article.to_param
          }
        }.to change{ Article.count }.by(-1)        
      end 
    end
  end
end
```

## Use Request instead of Controller Specs

**RSpec** and **Rails** are both encouraging specs be written for **Request** and _not_ **Controller**. There is currently still support for Controller specs, but guessing that there will be more deprecation of Controller spec functionality down the road. Based on the [release of RSpec 3.5](http://rspec.info/blog/2016/07/rspec-3-5-has-been-released/):

> The official recommendation of the Rails team and the RSpec core team is to write [request specs](https://www.relishapp.com/rspec/rspec-rails/docs/request-specs/request-spec) instead. 

- [README - Request specs | rspec/rspec-rails GitHub](https://github.com/rspec/rspec-rails#request-specs)
- [RSpec 3.5 has been released! | RSpec blog](http://rspec.info/blog/2016/07/rspec-3-5-has-been-released/)
- [RSpec — Controller or Request Specs?](https://medium.com/just-tech/rspec-controller-or-request-specs-d93ef563ef11)
- [When I use controller/request specs and when I don’t | Code with Jason](https://www.codewithjason.com/use-controller-request-specs-rails-dont/)
- [Replacing RSpec controller specs, part 1: Request specs | Everyday Rails](https://everydayrails.com/2016/08/29/replace-rspec-controller-tests.html)
- [Replacing RSpec controller specs, part 2: Feature specs | Everyday Rails](https://everydayrails.com/2016/09/05/replace-rspec-controller-tests.html)

## References
- [Controller specs | RSpec - Relish](https://relishapp.com/rspec/rspec-rails/v/4-0/docs/controller-specs)
- [How To: Test controllers with Rails (and RSpec) | Devise Wiki](https://github.com/heartcombo/devise/wiki/How-To:-Test-controllers-with-Rails-(and-RSpec))
- [Test helpers - Controller tests | Rails Setup](https://henrytabima.github.io/rails-setup/docs/devise/test-helpers#controller-tests)
- [Test helpers - Integration tests | Rails Setup](https://henrytabima.github.io/rails-setup/docs/devise/test-helpers#integration-tests)
- [Setup and test Rails 6.0 with RSpec, FactoryBot, and Devise](https://matthewhoelter.com/2019/09/12/setting-up-and-testing-rails-6.0-with-rspec-factorybot-and-devise.html)
- [A simple login test with RSpec, Devise, FactoryBot in Rails](https://medium.com/@yutafujii_59175/a-simple-login-test-with-rspec-devise-factorybot-in-rails-29aeb2ebc4ab)
- [How I learned to test my Rails applications, Part 4: Controller specs | Everyday Rails](https://everydayrails.com/2012/04/07/testing-series-rspec-controllers.html)