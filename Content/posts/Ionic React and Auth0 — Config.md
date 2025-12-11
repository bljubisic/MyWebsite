---
date: 2023-03-18 19:04
description: Ionic React and Auth0 — Config.
tags: Ionic, React, Auth0, iOS, Hybrid App Development
---
#  Ionic React and Auth0 — Config

### What is Auth0

I came across Auth0 in my current position as Frontend developer as a cool way to have all available social login possibilities as well as old fashioned email/password login, and all of that without anything on your FE or BE side. These possibilities are great if you are just exploring what your customers would like to see as a Login options.Integration with existing FE and BE is seamless and they provide you with good documentation for all major platforms. Why then I am writing this then? Well, we had very exotic setup on our side, at least on Frontend side. We are using combination of Ionic and React and all of that using capacitor. But more on that later.

### Client Setup
As said we are using Ionic + React and all that without cordova and with capacitor instead. This Capacitor thing does not pose a problem because you can still use Cordova plugins within it. This thing is that documentation for Ionic on Auth0 is available only for Angular and this created a bit of a issue within our team. But, after careful investigation (try and error phase) we concluded that you can use all of the Angular plugins with some of the React tweaks.

### Auth0 Configuration

When you signup for Auth0 a new application will be created for you, or you can do the same at any time. Once you do that you will get all application details for your new application. Those details we will use later when we are setting up our login setup. For now make sure you get two things:

    *   Domain
    *   Client ID

First thing you need to configure on your end is callback URL. This will have following format:

```
# replace YOUR_PACKAGE_ID with your app package ID 
YOUR_PACKAGE_ID://YOUR_DOMAIN/cordova/YOUR_PACKAGE_ID/callback
```

Domain you have from your application data and package id is your package id :).

Now, the next step is always configuring CORS on Auth0, but you can see this already in their documentation for Angular for example. Add at least localhost to your CORS setting within Auth0:

```
http://localhost, ionic://localhost, http://localhost:8100
```

### React Implementation

After this you’ll need to add necessary libraries. We are using npm so the command would look like this:

```
npm install auth0-js @auth0/cordova @ionic/storage --save
```

But I guess that installing using yarn would not be that much different.
Next thing to add are cordova plugins, and this would require a bit of tweaking because instead of Cordova we are using Capacitor

```
npm install --save @ionic-native/safari-view-controller
npm install --save cordova-plugin-customurlscheme
```

This *cordova-plugin-customurlscheme* is responsible for adding custom url scheme in your project but as we are not using Cordova we have to do by ourselves. On iOS you need to go to Xcode and open you project in there, and add in info.plist something like this:

```xml
<dict>
  <key>CFBundleURLSchemes</key>
  <array>
    <string>YOUR_PACKAGE_ID</string>
  </array>
</dict>
```

Also, you need to enable the app ability to be opened by following URL in AppDelegate.swift:

```swift
func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
  // Called when the app was launched with an activity, including      Universal Links.
  // Feel free to add additional processing here, but if you want the App API to support
  // tracking app url opens, make sure to keep this call
  return CAPBridge.handleContinueActivity(userActivity, restorationHandler)
}
```

So, as you can see, not that much work. I am dealing only with iOS here, but Android is not my thing anyway.
Now we are getting to the part where we have to create our code in Ionic itself. First of all we need to create a React component that will handle the URL redirects. We did this by adding AppUrlListener:

```typescript
import React, { useEffect } from 'react';
import { Plugins } from '@capacitor/core';
const { App: CapApp } = Plugins;
// eslint-disable-next-line @typescript-eslint/no-var-requires
const Auth0Cordova = require('@auth0/cordova');

const AppUrlListener: React.FC<any> = () => {
  useEffect(() => {
    CapApp.addListener('appUrlOpen', (data: any) => {
      Auth0Cordova.onRedirectUri(data.url);
    });
  });
  return null;
};
```

This will enable you app to continue the login process once your callback URL is called by Auth0. AppUrlListener must be invoked in App.tsx as a standalone tag.
After this you need to add Auth0 configuration variables:

```typescript
export const AUTH_CONFIG = {
  // Needed for Auth0 (capitalization: ID):
  clientID: 'YOUR_CLIENT_ID',
  // Needed for Auth0Cordova (capitalization: Id):
  clientId: 'YOUR_CLIENT_ID',
  domain: 'YOUR_DOMAIN',
  packageIdentifier: 'YOUR_PACKAGE_ID' // config.xml widget ID, e.g., com.auth0.ionic
};
```

Now you are ready to add your Login service, or component. We are using this React way, so once the page is loaded it will directly redirect to Auth0 Login page and start login process. This way customers have one less item to click and the Login process is seamless.

```typescript
const Auth0Cordova = require('@auth0/cordova');

const Client = new Auth0Cordova(CONFIG.AUTH_CONFIG);

export const SignIn: FC<StepInterface> = ({ currentStep, setNextStep }) => {
  const dispatch = useDispatch();
  
  useEffect(() => {
    const handleExchangeResponse = (res: any, rToken: string) => {
      // YOUR IMPLEMENTATION OF BACKEND
    };

    const loginWithAuth0 = () => {
      const options = {
        scope: 'openid profile offline_access',
      };

      Client.authorize(options, (err: any, authResult: any) => {
        if (err) {
          // todo show error
          return handleSocialLoginError('auth0', err);
        }

        const body = {
          // BACKEND CONFIGURATION
        };

        // BACKEND CALL
      });
    };

    loginWithAuth0();
  }, [dispatch]);
  
    return (
    <IonPage>
      {showError ? (
        <ErrorMessage>Something went wrong</ErrorMessage>
      ) : (
        <IonLoading isOpen={true} message={'Un Momento...'} />
      )}
    </IonPage>
  );
};
```

I have omitted some of the implementation specifics but even without this it is clear how is this used in React component. We are using useEffect to run this when the page is loaded. And this is all that is to have Auth0 running on React. As said it is rather easy to have it implemented this way. The only thing missing is sign out but this is even easier:

```typescript
import { SafariViewController } from '@ionic-native/safari-view-controller';

export const signUserOut = (): AppThunk => (dispatch) => {
  SafariViewController.isAvailable()
    .then((available: boolean) => {
      const domain = CONFIG.AUTH_CONFIG.domain;
      const clientId = CONFIG.AUTH_CONFIG.clientId;
      const pkgId = CONFIG.AUTH_CONFIG.packageIdentifier;
      const url = `https://${domain}/v2/logout?client_id=${clientId}&returnTo=${pkgId}://${domain}/cordova/${pkgId}/callback`;
      if (available) {
        SafariViewController.show({ url }).subscribe((result: any) => {
          if (result.event === 'loaded') {
            SafariViewController.hide();
            const { signOut } = signinSlice.actions;
            localStorage.removeItem('token');
            localStorage.removeItem('user');
            localStorage.removeItem('rToken');
            client.clearStore();
            dispatch(signOut());
          }
        });
      }
    })
    .catch((err) => {
      console.log(err);
    });
};
```


