# Enable Google sign-in for a non-white-labeled institute
1. Login into https://console.developers.google.com.
2. Select the project from the dropdown(check `All` projects if the project is not available in `Recent`).
3. Goto `credentials` tab.
4. Click `web Application` in `OAuth 2.0 client IDs`.
9. Enter institute URL in `Authorized JavaScript origins` & save.
10. Again go to `web Application` and copy `Client ID` & `Client secret` and enter in Testpress site at `Apps` -> `Social Login` & enable.

# Enable Google sign-in for a white-labeled institute

#### Phase 1 Create a project in Firebase console:
1. Login into https://console.firebase.google.com/ with institute email id.
2. Create a new project.
3. Give some name, edit analytic location as India & accept T&C.
4. Add testpress.in@gmail.com as owner through [this steps](https://support.google.com/firebase/answer/7000272?hl=en)
5. Accept invitation received in Testpress Gmail.

#### Phase 2 Update `OAuth consent screen` & `Authorized JavaScript origins` in Google developers console:
1. Login into https://console.developers.google.com.
2. Select the project from the dropdown(check `All` projects if the project is not available in `Recent`)
3. Goto `credentials` in the side panel.
4. Goto `OAuth consent screen` tab.
5. Modify app name & support email
6. Enter institute host URL in `Authorized domains` & save.
7. Perform [these steps](https://github.com/testpress/android/wiki/Enable-Google-sign-in#enable-google-sign-in-for-a-non-white-labeled-institute)
8. Perform [Provide custom Google API key for FCM](https://github.com/testpress/android/wiki/Enable-Google-sign-in#provide-custom-google-api-key-for-fcm) to support FCM in android app.

### Provide custom Google API key for FCM

#### Phase 1 copy server key:
1. Login into https://console.firebase.google.com/
2. Select project.
3. Click settings(gear) icon near `Project Overview` and `Project settings`.
4. Copy “Project id”.
5. Click `Service Accounts` tab and Click `Generate New Private Key`. This will download a json

#### Phase 2 Enter key in Testpress institute site:
1. Goto apps in settings from the admin account.
2. Click install `FCM`.
3. At `FCM Project Id` enter `Project Id` which is copied from Phase 1.
4. At `FCM Service account Private Key` paster the json which was downloaded in Phase 1