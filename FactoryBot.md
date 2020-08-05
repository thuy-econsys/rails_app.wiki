## `build` vs `create`

**`build`** is _instantiating_ an object, similar to `.new`. **`create`** _instantiates and saves_ the object to the database, similar to `.new` followed by a `.save` which is essentially a `.create`. Keep this in mind if you ever get _**rspec**_ error: 


```ruby
ActiveRecord::RecordInvalid:
        Validation failed: Email has already been taken
```

The **User** model has _uniqueness validation_ for the email attribute so the tests will not even run if you try to run `FactoryBot.create(:user)` if the values are hard-coded in your factory file. One way to get around the error is to use `sequence` to increment the FactoryBot object. 

```ruby
# ./spec/factories.rb
sequence(:email) { |n| "object-#{n}@example.com" } # object-4@example.com
```

- [when does factory girl create objects in db?](https://stackoverflow.com/questions/2697365/when-does-factory-girl-create-objects-in-db/2697416#2697416)
- [Why does my test fail when I use FactoryGirl in this manner? | StackOverflow](https://stackoverflow.com/questions/12416105/why-does-my-test-fail-when-i-use-factorygirl-in-this-manner)

## using `traits` 

### setup different users

- [factoryBot/GETTING_STARTED - Traits](https://github.com/thoughtbot/factory_bot/blob/master/GETTING_STARTED.md#traits)

## `attributes_for`

## References
- [Working Effectively with Data Factories Using FactoryBot](https://semaphoreci.com/community/tutorials/working-effectively-with-data-factories-using-factorygirl)