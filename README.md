# channel-talk-ios-cocoapods-specs

CocoaPods spec repository for the Channel Talk iOS SDK (`ChannelIOSDK`).

CocoaPods trunk became read-only on December 2, 2026. `ChannelIOSDK` 13.3.6 is the last version on trunk; newer versions are published here.

Swift Package Manager is the recommended installation method: https://github.com/channel-io/channel-talk-ios-framework

## Usage

Add both sources at the top of your Podfile. Declaring any `source` removes the default one, so the CocoaPods CDN line is required too.

```ruby
source 'https://github.com/channel-io/channel-talk-ios-cocoapods-specs.git'
source 'https://cdn.cocoapods.org/'

target 'YourApp' do
  pod 'ChannelIOSDK'
end
```

Then run `pod install --repo-update`.

Documentation: https://developers.channel.io/docs/ios-quickstart
