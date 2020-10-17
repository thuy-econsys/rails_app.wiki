```bash
rails generate devise:install
```
Set up your model 
```bash
rails generate devise user

rails db:migrate
```

To get some views for authenticating your users, run `rails generate devise:views` which invokes **Devise::Generators::SharedViewsGenerator** and generates these view directories: 

```bash
app/views/devise/
├── confirmations
│   └── new.html.erb
├── passwords
│   ├── edit.html.erb
│   └── new.html.erb
├── registrations
│   ├── edit.html.erb
│   └── new.html.erb
├── sessions
│   └── new.html.erb
├── shared
│   └── _links.html.erb
└── unlocks
    └── new.html.erb

6 directories, 8 files

```

But if you only want certain views, you can pass them as options after the `-v` flag. For basic authentication, **registrations/new.html.erb**  is the template for _signing up_ users; **registrations/edit.html.erb**, the template for updating user registration data; **sessions/new.html.erb**, the template for _signing in_ users. 
```bash
rails generate devise:views -v registrations sessions
```

Similar to the views, there's also a generator for controllers. Running `rails generate devise:controllers` evokes **Devise::Generators::ControllersGenerator**, which generates the following controllers:
```bash
app/controllers/users/
├── confirmations_controller.rb
├── omniauth_callbacks_controller.rb
├── passwords_controller.rb
├── registrations_controller.rb
├── sessions_controller.rb
└── unlocks_controller.rb

0 directories, 7 files
```

Methods are included but commented out. Unless you have specific reasons to override a method, there's rarely ever a need to expose your controllers. If you only want to expose specific controllers, pass them after the `-c` flag
```bash
rails generate devise:controllers -c registrations
```