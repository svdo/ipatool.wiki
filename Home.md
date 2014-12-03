# Managing Archives and Code Signing with Xcode

If you only have an ipa file that you want to resign, ipatool provides an easy way to do so. However, nowadays Xcode provides some tools that take away the need for ipatool if you follow some guidelines.

## Archives

### Creating Archives
When you release an iOS app using Xcode, you use the 'Archive' function in the 'Product' menu. This will create a bundle with extension `.xcarchive`. This bundle contains the built product as well as the debug symbols that you will need to analyse crash logs.

You can also create archives using the command line:

    xcodebuild -scheme SampleApp archive -archivePath SampleApp

This will create a bundle called `SampleApp.xcarchive` in the current working directory.

### Extract an IPA from an Archive

One thing that the archive does not contain, is the ipa itself. But you can easily extract it from an archive using the following command:

    xcodebuild -exportArchive -archivePath SampleApp\ 03-12-14\ 15.56.xcarchive -exportPath SampleApp

This will create an ipa with file name `SampleApp.ipa` in the current working directory. It is even possible to have the ipa resigned by using the command line parameters `-exportProvisioningProfile` and `-exportSigningIdentity`. For more information, please refer to the [`codebuild` man page](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/xcodebuild.1.html).