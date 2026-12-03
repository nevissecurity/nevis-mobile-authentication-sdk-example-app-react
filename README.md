![Nevis Logo](https://www.nevis.net/hubfs/Nevis/images/logotype.svg)

# Nevis Mobile Authentication React Native Example Application

[![Main Branch Commit](https://github.com/nevissecurity/nevis-mobile-authentication-sdk-example-app-react/actions/workflows/main.yml/badge.svg)](https://github.com/nevissecurity/nevis-mobile-authentication-sdk-example-app-react/actions/workflows/main.yml)
[![Release Candidate Build](https://github.com/nevissecurity/nevis-mobile-authentication-sdk-example-app-react/actions/workflows/release.yml/badge.svg)](https://github.com/nevissecurity/nevis-mobile-authentication-sdk-example-app-react/actions/workflows/release.yml)
[![Develop Branch Commit](https://github.com/nevissecurity/nevis-mobile-authentication-sdk-example-app-react/actions/workflows/develop.yml/badge.svg)](https://github.com/nevissecurity/nevis-mobile-authentication-sdk-example-app-react/actions/workflows/develop.yml)
[![Pull Request](https://github.com/nevissecurity/nevis-mobile-authentication-sdk-example-app-react/actions/workflows/pr.yml/badge.svg)](https://github.com/nevissecurity/nevis-mobile-authentication-sdk-example-app-react/actions/workflows/pr.yml)

This repository contains the example app demonstrating how to use the _Nevis Mobile Authentication Client SDK for React Native_ in a React Native application.
The Nevis Mobile Authentication SDK allows you to integrate passwordless authentication to your existing mobile app, backed by [FIDO UAF 1.1](https://fidoalliance.org/specs/fido-uaf-complete-specifications.zip).

Some features demonstrated in this example app are:

* Registering with QR code and app link URIs
* Simulating in-band authentication after registration
* Deregistering a registered account
* Changing the PIN of the PIN authenticator
* Changing the device information
* Using the SDK with the Authentication Cloud

Please note that the example app only demonstrates a subset of the SDK features. The main purpose is to demonstrate how the SDK can be used and not to cover all supported scenarios and use cases.

## Getting Started

Before you can actually start compiling and using the example application please ensure you have the following ready:

* An [Authentication Cloud](https://docs.nevis.net/authcloud/) instance provided by Nevis.
* An [access key](https://docs.nevis.net/authcloud/access-app/access-key) to use with the Authentication Cloud.

Your development setup has to meet the following prerequisites:

* iOS 15.1 or later
* Xcode 26.2, including Swift 6 or later
* Android 7 or later, with API level 24
* Android 10 or later, with API level 29, for the biometric authenticator to work
* Android 11 or later, with API level 30, for the device passcode authenticator to work
* Gradle 8.6 or later
* Android Gradle Plugin `com.android.tools.build:gradle` 8.2.1 or later
* Kotlin Gradle Plugin `org.jetbrains.kotlin:kotlin-gradle-plugin` 2.1.20 or later
* React Native 0.86.3

### Initialization

First open a terminal and run the `yarn` command in the root directory to get the React Native dependencies.

<details>
<summary>Android</summary>

1. The Nevis Mobile Authentication Client SDK for Android is published as a GitHub package. In order to be able to download it a valid GitHub account and a Personal Access Token is needed. Please define these in one of the following ways:
    * as environment variables.
    * in `gradle.properties` in `GRADLE_USER_HOME` directory or in Gradle installation directory.
    ```properties
    GH_USERNAME=<YOUR USERNAME>
    GH_PERSONAL_ACCESS_TOKEN=<YOUR PERSONAL ACCESS TOKEN>
    ```

2. Synchronize your [android](/android) project with Gradle if opened in Android Studio.

:warning: **Warning**\
The package repository only exposes the `debug` flavor. To use the `release` flavor contact us on [sales@nevis.net](mailto:sales@nevis.net).

</details>

<details>
<summary>iOS</summary>

Native iOS dependencies of this project are installed with [CocoaPods](https://cocoapods.org/), but the Nevis Mobile Authentication Client SDK for iOS is resolved through [Swift Package Manager](https://github.com/nevissecurity/nevis-mobile-authentication-sdk-ios-package) (SPM).

> :bangbang: **IMPORTANT** \
> **From version `5.5.0`, the example app uses Swift Package Manager (`NEVIS_USE_SPM=1`) to resolve the native SDK.** The CocoaPods trunk became read-only on December 2, 2026, so the native iOS SDK is published only as a Swift package from then on. The `NevisMobileAuthentication` and `NevisMobileAuthentication-Debug` pods are therefore no longer declared in the [Podfile](/ios/Podfile), the plugin's podspec adds the native SDK itself. CocoaPods is still used to install the plugin and React Native, `pod install` still has to be run.

Please install all dependencies by running

```bash
# Debug flavor
USE_FRAMEWORKS=dynamic NEVIS_USE_SPM=1 NEVIS_PRODUCT=NevisMobileAuthentication-Debug pod install

# Release flavor
USE_FRAMEWORKS=dynamic NEVIS_USE_SPM=1 pod install
```

| `NEVIS_PRODUCT`                       | Flavor                                                                                        |
|---------------------------------------|-----------------------------------------------------------------------------------------------|
| `NevisMobileAuthentication` (default) | Release: all protection mechanisms enabled, runs only on physical devices (no simulator)      |
| `NevisMobileAuthentication-Debug`     | Debug: a subset of the protection mechanisms, logging enabled, runs on devices and simulators |

> :bangbang: **IMPORTANT** \
> **Dynamic linkage is required** (`USE_FRAMEWORKS=dynamic`), as SPM dependencies are not compatible with static linking.

> :bulb: **NOTE** \
> SPM does not support configuration based linkage, only one flavor can be linked at a time. The flavor is chosen when `pod install` runs, not by the Xcode build configuration. Run `pod install` again with the proper `NEVIS_PRODUCT` value when you switch between Debug and Release builds.

Note that if you use the yarn scripts described in the Build & run section (`yarn pods` for Debug, `yarn pods:release` for Release), this will be done automatically.

**Bitcode Support**

As the native iOS SDK does not provide Bitcode support, the following post install step needs to be
added to the Podfile:

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['ENABLE_BITCODE'] = 'NO' # NMA SDK does not support Bitcode
    end
  end
end
```

</details>

### Configuration

Before being able to use the example app with your Authentication Cloud instance, you'll need to update the configuration file with the right host information.

Edit the `assets/config_authentication_cloud.json` file and replace

* the host name information with your Authentication Cloud instance

```json
{
  "sdk": {
    "hostname": "<YOUR INSTANCE>.mauth.nevis.cloud"
  }
}
```

#### Configuration Change

The example apps are supporting two kinds of configuration: `authenticationCloud` and `identitySuite`.

To change the configuration open the [ConfigurationLoader.ts](src/configuration/ConfigurationLoader.ts) file which describes the App Environment that should be used.
The `_appEnvironment` assignment should be changed in the constructor to one of the values already mentioned.

Due to the [Fast Refresh](https://reactnative.dev/docs/fast-refresh) feature of React Native, you can even change this while running the app, and after it is reloaded, you can start using the different environment without rebuilding the app (Note: this is only true when changing the TypeScript files and not native ones).

### Build & run

<details>
<summary>Android</summary>

If you configured everything properly, you can run the app on an Android device or Emulator with the following yarn command:

```bash
yarn android:run
```

</details>

<details>
<summary>iOS</summary>

If you configured everything properly, you're ready to build and run the example app on an iOS device or Simulator with the following yarn command:

```bash
yarn ios:run
```

Or by choosing Product > Run from Xcode, or by clicking the Run button in your project’s toolbar, similarly how you would run a native iOS application.

:point_up: **Note**\
Running the app on an iOS device requires codesign setup.

</details>

#### Speed up local builds with ccache

To speed up local builds you can enable `ccache`, a compiler cache that speeds up recompilation by caching previous compilations.

To enable `ccache`, follow these instructions:

- Install `ccache` on your machine. On macOS, you can use Homebrew:
```bash
brew install ccache
```

- Add the following environment variables:
```bash
 export USE_CCACHE=1\n
 export NDK_CCACHE=ccache\n
```
- Uncomment the `ccache_enabled: true` line in the Podfile

> **Warning** Pay attention not to commit the changes caused in the .pbxproj file!\
> The following values should be empty!\
> CC = "";\
> CXX = "";\
> LD = "";\
> LDPLUSPLUS = "";

Further information can be found in the [ccache documentation](https://ccache.dev/).

### Try it out

Now that the React Native example app is up and running, it's time to try it out!

Check out our [Quickstart Guide](https://docs.nevis.net/mobilesdk/quickstart).

## AI Assistant Support

This repository contains an [AGENTS.md](AGENTS.md) file with project context for AI coding assistants (e.g. Claude Code, Cursor, GitHub Copilot). `CLAUDE.md`, `.cursorrules` and `.github/copilot-instructions.md` are symlinks to it. It helps the assistant answer questions about configuring, running and adapting the example app, and about moving its SDK integration code into your own application.

#### Troubleshooting

##### Not enough space on Android emulator

When the Android emulator has insufficient internal memory the installation may fail with the error:

```bash
android.os.ParcelableException: java.io.IOException: Requested internal only, but not enough space
```

The solution is to increase the internal memory. In Android Studio

* Open the Virtual Device Manager.
* Select the emulator which you want to make changes then click on the edit button associated to it.
* Click on _Show Advanced Settings_ button to expose hidden things.
* Scroll down to the _Memory and Storage_ section and increase the amount of _Internal Storage_.
* Finally, hit the _Finish_ button to apply the changes. Reboot the Android emulator to ensure everything will work as expected.

## Integration Notes

In this section you can find hints about how the Nevis Mobile Authentication SDK is integrated into the example app.

* All SDK invocations are implemented in the corresponding view model class.
* All SDK specific user interaction related protocol implementation can be found in the [userInteraction](src/userInteraction) folder.

### Initialization

The [HomeViewModel](src/screens/HomeViewModel.ts) class is responsible for creating and initializing a [MobileAuthenticationClient](https://docs.nevis.net/mobilesdk/api-references/react_native/interfaces/MobileAuthenticationClient.html) instance which is the entry point to the SDK. Later this instance can be used to start the different operations.

### Registration

Before being able to authenticate using the Nevis Mobile Authentication SDK, go through the registration process. Depending on the use case, there are two types of registration: [in-app registration](#in-app-registration) and [out-of-band registration](#out-of-band-registration).

#### In-app registration

If the application is using a backend using the Nevis Authentication Cloud, the [AuthCloudApiRegistrationViewModel](src/screens/AuthCloudApiRegistrationViewModel.ts) class will be used by passing the `enrollment` response or an `appLinkUri`.

When the backend used by the application does not use the Nevis Authentication Cloud the name of the user to be registered is passed to the [UsernamePasswordLoginViewModel](src/screens/UsernamePasswordLoginViewModel.ts) class.
If authorization is required by the backend to register, provide an [AuthorizationProvider](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/AuthorizationProvider.html). In the example app a [CookieAuthorizationProvider](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/CookieAuthorizationProvider.html) is created from the cookies obtained by the `login()` function (see [UsernamePasswordLoginViewModel](src/screens/UsernamePasswordLoginViewModel.ts)).

#### Out-of-band registration

When the registration is initiated in another device or application, the information required to process the operation is transmitted through a QR code or a link. After the payload obtained from the QR code or the link is decoded the [OutOfBandOperationHandler](src/userInteraction/OutOfBandOperationHandler.ts) class starts the out-of-band operation.

### Authentication

Using the authentication operation, you can verify the identity of the user using an already registered authenticator. Depending on the use case, there are two types of authentication: [in-app authentication](#in-app-authentication) and [out-of-band authentication](#out-of-band-authentication).

#### In-app authentication

For the application to trigger the authentication, the name of the user is provided to the [SelectAccountViewModel](src/screens/SelectAccountViewModel.ts) class.

#### Out-of-band authentication

When the authentication is initiated in another device or application, the information required to process the operation is transmitted through a QR code or a link. After the payload obtained from the QR code or the link is decoded the  [OutOfBandOperationHandler](src/userInteraction/OutOfBandOperationHandler.ts) class starts the out-of-band operation.

#### Transaction confirmation

There are cases when specific information is to be presented to the user during the user verification process, known as transaction confirmation. The [AuthenticatorSelectionContext](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/AuthenticatorSelectionContext.html) and the [AccountSelectionContext](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/AccountSelectionContext.html) contain string with the information. In the example app it is handled in the [AccountSelectorImpl](src/userInteraction/AccountSelectorImpl.ts) class.

### Deregistration

The [HomeViewModel](src/screens/HomeViewModel.ts) class is responsible for deregistering either a user or all of the registered users from the device.

### Other operations

#### Change PIN

With the change PIN operation you can modify the PIN of a registered PIN authenticator for a given user. It is implemented in:
* in case of a single registered user see the [HomeViewModel](src/screens/HomeViewModel.ts) class.
* in case of multiple registered users see the [SelectAccountViewModel](src/screens/SelectAccountViewModel.ts) class.

#### Change password

With the change password operation you can modify the password of a registered Password authenticator for a given user. It is implemented in:
* in case of a single registered user see the [HomeViewModel](src/screens/HomeViewModel.ts) class.
* in case of multiple registered users see the [SelectAccountViewModel](src/screens/SelectAccountViewModel.ts) class.

#### Decode out-of-band payload

Out-of-band operations occur when a message is delivered to the application through an alternate channel like a push notification, a QR code, or a deep link. With the help of the [OutOfBandOperationHandler](src/userInteraction/OutOfBandOperationHandler.ts) class the application can create an [OutOfBandPayload](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/OutOfBandPayload.html) either from a JSON or a Base64 URL encoded String. The [OutOfBandPayload](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/OutOfBandPayload.html) is then used to start an [OutOfBandOperation](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/OutOfBandOperation.html), see chapters [Out-of-Band Registration](#out-of-band-registration) and [Out-of-Band Authentication](#out-of-band-authentication).

#### Fetch pending operations

Fetching the pending out-of-band operations of the registered accounts is implemented in the [HomeViewModel](src/screens/HomeViewModel.ts) class. The fetch operation completes with a [PendingOutOfBandOperationsResult](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/PendingOutOfBandOperationsResult.html), containing a set of [PendingOutOfBandOperation](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/PendingOutOfBandOperation.html) objects together with their payloads, if there are any. If pending out-of-band operations are found, the [OutOfBandPayload](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/OutOfBandPayload.html) of the latest one is processed by the [OutOfBandOperationHandler](src/userInteraction/OutOfBandOperationHandler.ts) class the same way as a payload obtained from a QR code or a deep link. If there is no pending out-of-band operation, nothing happens.

#### Change device information

During registration, the device information can be provided that contains the name identifying your device, and also the Firebase Cloud Messaging registration token. Updating both the name is implemented in the [DeviceInformationChangeViewModel](src/screens/DeviceInformationChangeViewModel.ts) class.

> [!NOTE]
> Firebase Cloud Messaging is not supported in the example app.

#### Get information

You can use the [LocalData](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/LocalData.html) to obtain the following information (see the [HomeViewModel](src/screens/HomeViewModel.ts) class):
- The registered accounts.
- The device information.
- The authenticator information.

#### Get MetaData

The [HomeViewModel](src/screens/HomeViewModel.ts) class is responsible for obtaining the information of the SDK and the application with the help of [MetaData](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/MetaData.html), such as the SDK version, the application facet identifier and the certificate fingerprint.

#### Get device capabilities

The [HomeViewModel](src/screens/HomeViewModel.ts) class is responsible for obtaining the information about what the device can support with the help of [DeviceCapabilities](https://docs.nevis.net/mobilesdk/api-references/react_native/classes/DeviceCapabilities.html). It informs about whether the device supports [full basic FIDO UAF attestations](https://docs.nevis.net/mobilesdk/concept/security-considerations#surrogate-basic-and-full-basic-attestation) or not.

### Error handling

As this is an example app, we are directly showing the technical error occurring. Be aware that this is not to be considered best practice. Your own production app should handle the errors in a more appropriate manner such as providing translations for all your supported languages as well as simplifying the error message presented to the end-user in a way non-technical adverse people can understand and act upon them.

© 2023 made with ❤ by Nevis
