## Google Cloud Messaging (GCM)

1. Open up Google Developer Panel (https://console.developers.google.com). 
2. Create a project, on **Home** there's `#ID`: That's your `SenderID`. 
3. Go to **API > Credentials**, create a `server API key` `XXXXXXXXXXXXXX_XXXXXXXXXXXX_XXXXXXXXXXX`

4. If not enabled by default: check **API > Enabled APIs** and ensure `Google Cloud Messaging for Android` is **Enabled**.

**App #ID** goes in your mobile APP, **API key** goes to your server to dispatch notifications.