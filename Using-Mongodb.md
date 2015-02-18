MongoDB support is implemented using [Mongoid](https://github.com/mongoid/mongoid), so you can create apps and notifications using an API almost identical to ActiveRecord.

* Add `gem 'rpush-mongoid'` to your Gemfile.
* Set `config.client = :mongoid` in `rpush.rb`.
* That's it!