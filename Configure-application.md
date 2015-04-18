### How to configure:

Use chaskiq as a gem in a rails project.

+ gem 'chaskiq' in your gemfile and execute bundle install
+ `rails generate chaskiq:install` (will add an initializer , route & migrations)
+ `rake db:migrate`

+ config/initializers/active_job.rb
  ```ActiveJob::Base.queue_adapter = :sidekiq```

### initializer example:
```ruby
Chaskiq::Config.setup do |config|
  #config.authentication_method = :authenticate_user!
  config.ses_access_key = ENV['FOG_ACCESS_KEY_ID']
  config.ses_access_secret_key = ENV['FOG_SECRET_ACCESS_KEY']
  config.s3_bucket = ENV['FOG_BUCKET']
  config.chaskiq_secret_key = "chaskiq123"
end
```

### Secure system:

you can use any user system just configue Chaskiq authentication method for controllers.

assuming you are using device, to protect the admin paths you will use the device's auth method for controllers as is.

config/initializers/chaskiq.rb

```ruby
Chaskiq::Config.setup do |config|
  config.authentication_method = :authenticate_user!
end
```