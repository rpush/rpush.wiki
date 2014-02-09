* Replace `rapns` with `rpush` in your gemfile. Run `bundle`.
* Run `rails g rpush` - it should detect your older Rapns migrations and drop in `rename_rapns_to_rpush.rb`.
* Run `rake db:migrate`
* Transfer your config and reflection hooks from `config/initializers/rapns.yml` to `rpush.yml`
