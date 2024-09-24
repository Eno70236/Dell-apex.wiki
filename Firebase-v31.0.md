Version 10.0.0 - October 13, 2022
(Android) Update to Firebase Android BoM version 31.0.0.
(iOS) Update to Firebase Cocoapods version 10.0.0.
Remove unused headers for Performance Monitoring and Test Lab from the package.
AdMob
(iOS) Temporarily pinned AdMob dependency to a special version of the Google-Mobile-Ads-SDK Cocoapod, "7.69.0-cppsdk3", to maintain compatibility with version 10.x of the Firebase iOS SDK.
Authentication
(Android/iOS) Deprecating PhoneAuthProvider::kMaxTimeoutMs. The actual range is determined by the underlying SDK, ex. [PhoneAuthOptions.Builder from Android SDK](https://firebase.google.com/docs/reference/android/com/google/firebase/auth/PhoneAuthOptions.Builder).