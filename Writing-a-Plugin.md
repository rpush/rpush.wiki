Plugins are essentially a thin wrapper around the [Reflection API](https://github.com/rpush/rpush/wiki/Reflection-API).

Lets take a look at an example:

```ruby
plugin = Rpush.plugin(:my_plugin)
plugin.url = 'https://github.com/me/my_plugin'
plugin.description = "My example plugin, it's awesome!"
```

These are the basic requirements of our plugin, all plugins must have this!

Next lets add some configuration options to our plugin:

```ruby
```