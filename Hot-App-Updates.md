# Hot App Updates

If you signal the rpush process with `HUP` it will synchronize with the current `Rpush::App` configurations. This includes adding an app, removing and increasing/decreasing the number of connections an app uses.

This synchronization process does not pause the delivery of notifications to unchanged apps.
