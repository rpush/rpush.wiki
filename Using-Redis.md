Redis support is implemented using [Modis](https://github.com/ileitch/modis), so you can create apps and notifications using an API almost identical to ActiveRecord.

* Add `gem 'rpush-redis'` to your Gemfile.
* Set `config.client = :redis` in `rpush.rb`.
  * Set `config.redis_options` if needed.
* That's it!