### Installation in VPS

We strongly recommend Chaskiq installation in VPS to reduce costs at minimun, it will work fine in Heroku environment but the costs of a Web worker and a Background worker could reach $70USD quicky. also note that the limit of Free Postgres database are very short, 10k records and you are done.

Personally I find that DigitalOcean vps provider is very good and also very cheap, you can get Chaskiq up & running with a 1GB RAM at $10USD.

Required stuff:

+ Redis server.
+ Mysql or Postgres installation.
+ ruby 2.1.0 with bundler and rails installed, (rbenv or rvm recommended for manage this). 
+ Nodejs or set therubyracer gem in Gemfile in order to get your assets precompiled for production.  
+ Capistrano to deploy app (see capistrano section)

let me know if you need help with the installation. 