# Errors and Common Problems

## ADAuthenticationError

ADAuthenticationErrors are provided in all callbacks in the ADAuthenticationResult's error
property when an error occurs. They can be used to have the application display more
more informative errors to the user, however ADAL Error messages are not localized. All
ADAuthenticationErrors are logged with the ADAL logger as well.

## Common problems

**Application, using the ADAL library crashes with the following exception:**<br/> 
*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '+[NSString isStringNilOrBlank:]: unrecognized selector sent to class 0x13dc800'<br/>

**Solution:** Make sure that you add the -ObjC flag to "Other Linker Flags" build setting
of the application. For more information, see Apple documentation for using static
libraries:<br/> https://developer.apple.com/library/ios/technotes/iOSStaticLibraries/Articles/configuration.html#//apple_ref/doc/uid/TP40012554-CH3-SW1.

**Log ins are not persisting, Cache always returns empty**<br/>

**Solution:** Either add the "com.microsoft.adalcache" keychain sharing entitlement to
your application, or disable keychain sharing by passing in your application's bundle id
in ADAuthenticationSettings:

```Objective-C
    [[ADAuthenticationSettings sharedInstance] setSharedCacheKeychainGroup:nil];
```

**ADAL keeps returning SSL errors in iOS 9 and later**

iOS 9 added App Transport Security (ATS). ATS restricts apps from accessing the internet unless they meet several security requirements including TLS 1.2 and SHA-256. It also prevents network traces that rely on self signed certs to crack SSL from working. Disabling ATS must be done in the Application's info.plist file, see [documentation on the NSAppTransport info.plist key](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW33) for more information.

[[SSL Issues (NSURLError -1200)|SSL-issues]]

[Keychain Error -25243](http://stackoverflow.com/questions/32521104/cannot-add-a-new-item-in-the-keychain-error-code-25243-in-adal-ios)

[A Different User Was Authenticated [Answer updated!]](http://stackoverflow.com/questions/26694432/adal-ios-different-user-was-authenticated-expected-useramydomain-com-actual)

[iOS 11.3.x and iOS 11.4.x network connection lost issues](https://github.com/AzureAD/azure-activedirectory-library-for-objc/wiki/iOS-11.3-and-11.4-issues-(network-connection-lost))