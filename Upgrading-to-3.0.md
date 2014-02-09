3.0 is a backwards incompatible release that adds supports for GCM (Google Cloud Messaging).

* App and Notification classes are now namespaced.
* App and Notification now also use ActiveRecord associations rather than string keys.

## Upgrade Steps

*Backup your development database if it's not easily regenerated. 3.0 adds a migration that alters schema.*

* Add `gem 'rpush', '3.0.0.beta.1'` to your Gemfile.
* `rails g rpush` to generate upgrade migration.
* `rake db:migrate`

### New API

```ruby
app = Rpush::Apns::App.new
app.name = 'My iOS App'
app.certificate = '...'
app.environment = 'development'
app.save!

n = Rpush::Apns::Notification.new
n.app = app
n.device_token = '...'
n.alert = '...'
n.save!
```
