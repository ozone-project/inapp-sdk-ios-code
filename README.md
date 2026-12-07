## Install with CocoaPods

For Ozone SDK 3.4.1 and later, install directly from the SDK repository. The
release tag contains both the SDK code and `PrebidMobile.podspec`.

```ruby
platform :ios, '15.0'
use_frameworks!

target 'YourApp' do
  pod 'PrebidMobile',
      :git => 'https://github.com/ozone-project/inapp-sdk-ios-code.git',
      :tag => 'ozone-3.4.1'
  pod 'Google-Mobile-Ads-SDK', '13.13.0'
  pod 'UsercentricsUI', '~> 2.11.3'
  # For instream video
  pod 'GoogleAds-IMA-iOS-SDK', '~> 3.33.0'
  pod 'GoogleAppMeasurement'
  pod 'GoogleUtilities'
  pod 'PromisesObjC'
  pod 'nanopb'
end

# Xcode 27 requires all generated Pod targets to use iOS 15 or newer.
post_install do |installer|
  installer.pods_project.targets.each do |pod_target|
    pod_target.build_configurations.each do |build_configuration|
      build_configuration.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      build_configuration.build_settings.delete('EXCLUDED_ARCHS[sdk=iphonesimulator*]')
    end
  end
end
```

To test the branch before the release tag is available, use
`:branch => 'ozone-3.4.1'` in place of `:tag => 'ozone-3.4.1'`.

Run `pod install`. If upgrading an app already locked to a previous Prebid
version, use `pod update PrebidMobile` to update that dependency. Continue to use
`import PrebidMobile` in Swift.

The separate `inapp-sdk-ios-podspec` repository ends at 3.0.2. If your existing
Prebid entry uses its `:source` URL, replace that entry with the Git dependency
above. Keep the app's other dependencies in its Podfile.

## Install with Swift Package Manager

**Starting with Ozone SDK 3.4.1, you can add the SDK to your iOS app as a Swift package.**

1. In Xcode, open your app project and choose **File → Add Package Dependencies…**.
2. Enter the Ozone SDK repository URL:

   ```text
   https://github.com/ozone-project/inapp-sdk-ios-code.git
   ```

3. Set the dependency rule to **Branch** and enter `ozone-3.4.1`.
4. Click **Add Package**, then add the **OzonePrebidMobile** library product to your app target.
5. In your Swift code, use `import PrebidMobile`.

If your app already installs Ozone through CocoaPods, remove its `pod 'PrebidMobile'` entry and run `pod install` before adding the Swift package. Keep the other pods your app uses.

## Manual framework integration

Contact us for a framework build you can manually import into your project (XCFramework Binary distribution)

## Changes in this version

- Ported the Ozone changes from the 3.0.2 fork to Prebid Mobile 3.4.1.

## Code changes required compared to v3.0.2

- See the 'Ozoner' app code for code changes
- Specific changes:
  - no changes to the implementation

## Other changes

- The example app Podfile pins `Google-Mobile-Ads-SDK` to `13.13.0`, the final release Google published to CocoaPods. Existing CocoaPods releases remain available. Google stopped publishing new iOS Mobile Ads SDK and mediation adapter versions to CocoaPods on December 2, 2026. Use Swift Package Manager for future Google Mobile Ads updates. [Google’s CocoaPods migration announcement](https://developers.google.com/ads/blog/posts/2026/11/prepare-for-cocoapods-read-only-mode)
- If your app is upgrading from Google Mobile Ads v12, review the API changes in [Google’s v12-to-v13 migration guide](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/migration#migrate-from-v12-to-v13).
