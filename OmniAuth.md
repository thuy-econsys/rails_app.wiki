
- add gem
- update User model with OmniAuth columns `provider` and `uid`: `rails g migration AddOmniauthToUsers provider:string uid:string`
- configure your OmniAuth strategy for desired provider. if using Devise, establish your provider with `config.omniauth` in `config/initializers/devise.rb`. the less Devise-dependent option, especially if you only want to use only OmniAuth to authenticate users, is to configure in a separate file, `config/initializers/omniauth.rb`:
```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :twitter, Rails.application.secrets.omniauth_provider_key, Rails.application.secrets.omniauth_provider_secret
end
```

- if using Devise, include `:omniauthable` module to Devise in the user model 

# CAS

[`omniauth-cas`](https://github.com/dlindahl/omniauth-cas) is a developer created strategy for [CAS](https://www.apereo.org/projects/cas) provider based off of the official OmniAuth CAS strategy. See [List of Provider Strategies](https://github.com/omniauth/omniauth/wiki/List-of-Strategies).

[OAuth/OpenID Authentication](https://apereo.github.io/cas/5.2.x/installation/OAuth-OpenId-Authentication.html)

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :cas, host: 'cas.yourdomain.com', url: 'yourdomain.com',
  fetch_raw_info: Proc.new { |strategy, opts, ticket, user_info, rawxml|
    return {} if user_info.empty? || rawxml.nil? # Auth failed

    extra_info = ExternalService.get(user_info[:user]).attributes
    extra_info.merge!({'roles' => rawxml.xpath('//cas:roles').map(&:text)})
    extra_info
  }
end
```

## References
* [Devise-OmniAuth wiki](https://github.com/heartcombo/devise/wiki/OmniAuth:-Overview)
* [How To Setup Devise and OmniAuth for Your Rails Application](https://www.adrianprieto.com/how-to-setup-devise-and-omniauth-for-your-rails-application/)
* [How To Configure Devise and OmniAuth for Your Rails Application](https://www.digitalocean.com/community/tutorials/how-to-configure-devise-and-omniauth-for-your-rails-application)
* [Google OAuth + Rails 5 using Devise and OmniAuth](https://medium.com/@adamlangsner/google-oauth-rails-5-using-devise-and-omniauth-1b7fa5f72c8e)
* [[Ruby on Rails] Devise + Omniauth Authentication](https://qiita.com/YutoYasunaga/items/97f26514375956665fa8)
* [Add Omniauth GitHub to Your Rails App on Top of Devise](https://remimercier.com/omniauth-github-rails-app-with-devise/)
* [Devise, Omniauth & Rails - User Authentication Made Easy](https://leonorpdx.github.io/devise_omniauth_and_rails)
* [Rails and OmniAuth GitHub repo](https://github.com/RailsApps/rails-omniauth) example of just **OmniAuth** authentication for a Rails project. 
