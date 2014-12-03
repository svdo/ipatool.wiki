# Managing Archives and Code Signing with Xcode

If you only have an ipa file that you want to resign, ipatool provides an easy way to do so. However, nowadays Xcode provides some tools that mostly take away the need for ipatool if you follow some guidelines.

## Archives

### Creating Archives
When you release an iOS app using Xcode, you use the 'Archive' function in the 'Product' menu. This will create a bundle with extension `.xcarchive`. This bundle contains the built product as well as the debug symbols that you will need to analyse crash logs.

You can also create archives using the command line:

    xcodebuild -scheme SampleApp archive -archivePath SampleApp

This will create a bundle called `SampleApp.xcarchive` in the current working directory.

### Extract an IPA from an Archive

One thing that the archive does not contain, is the ipa itself. But you can easily export it from an archive using the following command:

    xcodebuild -exportArchive -archivePath SampleApp\ 03-12-14\ 15.56.xcarchive -exportPath SampleApp

This will create an ipa with file name `SampleApp.ipa` in the current working directory. It is even possible to have the ipa resigned by using the command line parameters `-exportProvisioningProfile` and `-exportSigningIdentity`. For more information, please refer to the [`xcodebuild` man page](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/xcodebuild.1.html).

## Recommendation

My recommendation therefore is that you always archive all your `.xcarchive` bundles in a safe location. You can use them for resigning ipa's and for analysing crash logs.

## Note: Bundle Identifiers

The only thing that ipatool can do for you, that xcodebuild cannot, is changing the bundle identifier. A use case for this is testing an App Store ipa. Normally, you cannot run App Store ipa's yourself before uploading them to iTunes Connect, because they have to be installed from the App Store. Using ipatool, you can resign them using your Enterprise program's provisioning profile. Since bundle identifiers must be unique, the Enterprise program must use different bundle identifiers than the App Store program, so you will need to change the bundle identifier as well in this case. Please note that changing the bundle identifier will give you issues if you use the iOS keychain in your app.