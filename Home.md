Welcome to the **Testpress Android APP** wiki!

## Steps to publish a new app

1 - Create image assets for the app. [Ref](https://github.com/testpress/android/wiki/Custom-images-for-institutes)

2 - Create an app in a firebase project. [Ref](https://github.com/testpress/android/wiki/Download-google-servies.json-file)

3 - Update the `google-services.json` file with the newly created app google JSON file in firebase.

4 - Update `config.json` file. [Ref](https://github.com/testpress/android/wiki/Update-config-JSON-file)

5 - Generate a signed app or bundle.

	> Android studio->Build->Generate signed Bundle/App->Select APK or bundle->Provide keystore file path->Select release,v1 & v2->Finish

### Can be done after deploying

6 - Generate and add a hash key for retrieving OTP SMS automatically in Institute settings (Android app hash key). [Ref](https://github.com/testpress/android/wiki/Generate-android-app-hash-key)

7 - Update **Google API Key for GCM** present in `Institute->apps->Google App`. Check [Ref](https://github.com/testpress/android/wiki/Enable-Google-sign-in#provide-custom-google-api-key-for-fcm)

8 - Update Facebook and Google id for Social-Login present in `Institute->apps->Social-Login`. Also, add the valid domain URL in the developer console. Check [Ref](https://github.com/testpress/android/wiki/Enable-Google-sign-in#user-content-phase-2-update-oauth-consent-screen--authorized-javascript-origins-in-google-developers-console)

9 - Publish the app in the store. [Ref](https://github.com/testpress/android/wiki/Publish-the-app.)
