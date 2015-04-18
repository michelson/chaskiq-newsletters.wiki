### How to configure:

Use chaskiq as a gem in a rails project.

+ gem 'chaskiq' in your gemfile and execute bundle install
+ rails generate chaskiq:install (will add an initializer , route & migrations)
+ rake db:migrate

+ config/initializers/active_job.rb
  ```ActiveJob::Base.queue_adapter = :sidekiq```

### Secure system:

you can use any user system just configue Chaskiq authentication method for controllers.

assuming you are using device, to protect the admin paths you will use the device's auth method for controllers as is.

config/initializers/chaskiq.rb

```ruby
Chaskiq::Config.setup do |config|
  config.authentication_method = :authenticate_user!
end
```