The embedding API allows you to start Rpush within an existing process. Calling `Rpush.embed` will start Rpush in a thread. Rpush will attach an `at_exit` hook to perform a graceful shutdown. If you need to manually shutdown Rpush you can call `Rpush.shutdown`.

The embedding API also provides `Rpush.sync` for synchronizing apps (aka [Hot App Updates](https://github.com/rpush/rpush/wiki/Hot-App-Updates)).

Please note that only a single instance of Rpush should ever be running per Rails environment. If you deploy multiple instances of your application and intend to start Rpush within one of those instances, you will need to ensure only a single instance spawns Rpush.
