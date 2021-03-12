- [ ] enable email notifications for both email as well as password changes in `config/initializers/devise.rb`. Devise disables these by default.
- [ ] implement [Input Validations](https://github.com/thuy-econsys/rails_app/wiki/Input-validations)
  - [ ] review difference between `password.blank?` and `password.present?`

References
---
- [Rails Security Checklist |  eliotsykes/rails-security-checklist GitHub](https://github.com/eliotsykes/rails-security-checklist)
- [Zen Rails Security Checklist | brunofacca/zen-rails-security-checklist GitHub](https://github.com/brunofacca/zen-rails-security-checklist)
- [Secure Rails - Rails security best practices | ankane/secure_rails GitHub](https://github.com/ankane/secure_rails)
- [How To: Command Injections | HackerOne](https://www.hackerone.com/blog/how-to-command-injections) - goes over RCE (Remote Code Execution) using Ruby scripts