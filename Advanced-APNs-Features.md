## Mobile Device Management
```ruby
n = Rpush::Apns::Notification.new
n.mdm = "magic"
n.save!
```

## Assigning a Hash to alert

Please refer to Apple's [documentation](http://developer.apple.com/library/ios/#documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/ApplePushService/ApplePushService.html#//apple_ref/doc/uid/TP40008194-CH100-SW1) (Tables 3-1 and 3-2).

## Custom Headers

There might be some cases where you'll need to add extra headers to the APNS call. E.g. From iOS 13 onwards, silent notifications can only be sent if you include the `apns-push-type` header with the `background` value. More details on custom headers [here](https://developer.apple.com/documentation/usernotifications/setting_up_a_remote_notification_server/sending_notification_requests_to_apns).

To include a custom header, simply include the `headers` hash on your notification payload:

```ruby
n = Rpush::Apnsp8::Notification.new
n.data = {
  'headers' => {
    'apns-push-type' => 'background'
  }
  <rest of your payload here>
}
```