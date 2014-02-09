## Mobile Device Management
```ruby
n = Rpush::Apns::Notification.new
n.mdm = "magic"
n.save!
```

## Assigning a Hash to alert

Please refer to Apple's [documentation](http://developer.apple.com/library/ios/#documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/ApplePushService/ApplePushService.html#//apple_ref/doc/uid/TP40008194-CH100-SW1) (Tables 3-1 and 3-2).

