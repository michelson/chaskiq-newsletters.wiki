### Upload to Heroku

You can use chaskiq in any VPS server, the required services are Redis and mysql/postgres. And you have to run sidekiq side by side with your app server.

in Heroku for example you will have to use 2 services, declared in your Procfile.

```ruby
worker: bundle exec sidekiq -q default -q mailers
web: bundle exec rainbows -c config/rainbows.rb -p $PORT
```
and add the redis_to_go addon.

config/rainbows.rb
```ruby
worker_processes 3
timeout 30
preload_app true

Rainbows! do
  use :EventMachine
end

before_fork do |server, worker|
  if defined?(ActiveRecord::Base)
    ActiveRecord::Base.connection.disconnect!
  end
end
```

config/initializers/sidekiq.rb
```ruby
require "redis"
require "sidekiq"

if Rails.env.production?
  uri = URI.parse(ENV["REDISTOGO_URL"])
  REDIS = Redis.new(url: ENV["REDISTOGO_URL"])


  Sidekiq.configure_client do |config|
    config.redis = {url: ENV["REDISTOGO_URL"]}
    #Sidekiq::RedisConnection.create(:namespace => "resque")
  end

  Sidekiq.configure_server do |config|
    config.redis = {url: ENV["REDISTOGO_URL"]}
    #Sidekiq::RedisConnection.create(:namespace => "resque")
  end

end
```