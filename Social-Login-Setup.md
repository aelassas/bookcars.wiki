### Social Login Setup (Google, Apple, Facebook)

BookCars supports social login integration through **Google**, **Apple**, and **Facebook**. To enable these authentication providers, you need to create developer credentials for each provider and configure your `frontend/.env`, `backend/.env` and `mobile/.env` files accordingly.

#### Table of Contents
* [Prerequisites](#prerequisites)
* [1. Google Authentication](#1-google-authentication)
  * [Frontend](#frontend)
  * [Mobile App](#mobile-app)
* [2. Apple Authentication](#2-apple-authentication)
* [3. Facebook Authentication](#3-facebook-authentication)
  * [Frontend](#frontend-1)
  * [Mobile App](#mobile-app-1)
* [Notes](#notes)


#### Prerequisites

Before getting started, make sure the following environment variables are correctly configured in your `backend/.env` file. These settings are essential for authentication to work properly. If any of them are misconfigured, login and session handling may fail.

```env
BC_AUTH_COOKIE_DOMAIN=localhost  
BC_ADMIN_HOST=http://localhost:3001/  
BC_FRONTEND_HOST=http://localhost/
```

Replace `localhost` with your actual domain name.

For example, if your admin panel is accessible at `https://admin.domain.com/`, set the variables as follows:
```env
BC_AUTH_COOKIE_DOMAIN=domain.com
BC_ADMIN_HOST=https://admin.domain.com/  
BC_FRONTEND_HOST=https://domain.com/  
```

**Notes:**

- `BC_AUTH_COOKIE_DOMAIN` should be a top-level domain (e.g., `domain.com`) — not a subdomain — to allow cookie sharing between the admin panel and frontend.
- Use HTTPS in production environments (e.g., `https://admin.domain.com/`, `https://domain.com/`).


#### 1. Google Authentication

##### Frontend

To enable Google Sign-In:

1. Go to the [Google Cloud Console](https://console.cloud.google.com/apis/credentials).
2. Create a new **OAuth 2.0 Client ID** under **APIs & Services > Credentials**.
3. Choose **Web Application** as the application type.
4. Add your **authorized JavaScript origins** and **redirect URIs** (e.g., `https://yourdomain.com`).
5. Copy the **Client ID** and set it in your `backend/.env` file:
   ```env
   BC_GOOGLE_CLIENT_ID=your-google-client-id
   ```
6. Copy the **Client ID** and set it in your `frontend/.env` file:
   ```env
   VITE_BC_GG_APP_ID=your-google-client-id
   ```
7. Make sure the OAuth consent screen is properly configured and published for external use.

##### Mobile App

For the mobile app, configure Google Authentication as follows:

1. Create a new project in the [Firebase Console](https://console.firebase.google.com/) and open **Project Settings**. (gear icon in the left sidebar).
1. Enable Google authentication under **Build > Authentication > Sign-in method > Google**.
1. Add an **Android application**.
1. Download the `google-services.json` file and copy it into `./mobile`.
1. Add an **iOS application**.
1. Download the `GoogleService-Info.plist` file and copy it into `./mobile`.
1. Add your SHA-1 fingerprint to your **Android and iOS applications** in the [Firebase Console](https://console.firebase.google.com/) (required for Google Sign-In). You can generate it locally with: `cd ./mobile/android && ./gradlew signingReport` (use the SHA-1 under the `debug` variant). For production builds, configure and retrieve the correct SHA-1 using **EAS credentials**. (`cd ./mobile && eas credentials` > choose Android > Production > Keystore).
1. Go to the [Google Cloud Console – Credentials](https://console.cloud.google.com/apis/credentials), select your project, open **OAuth 2.0 Client IDs**, and copy the **Web application**. client ID (create one if it does not exist).
1. Set the Web Client ID in `mobile/.env` as follows:
   ```env
   BC_GOOGLE_WEB_CLIENT_ID=your-google-web-client-id
   ```
1. Set the Web Client ID `backend/.env` as follows:
   ```env
   BC_GOOGLE_MOBILE_CLIENT_ID=your-google-client-id
   ```
1. Restart the backend server

#### 2. Apple Authentication

To enable Apple Sign-In:

1. Go to the [Apple Developer Account Portal](https://developer.apple.com/account/resources/).
2. Register a new **Service ID** and enable **Sign in with Apple**.
3. Configure your **Web Authentication** settings:
   - Add your domain.
   - Add a return URL (e.g., `https://yourdomain.com/apple/callback`).
4. Generate a **key** for the service:
   - Save your **Client ID**, **Team ID**, **Key ID**, and **Private Key (.p8 file)**.
5. Set the Apple Service ID in your `backend/.env` file (web and mobile if you want to use apple login in iOS app):
   ```env
   BC_APPLE_CLIENT_ID_WEB=your-apple-service-id
   BC_APPLE_CLIENT_ID_MOBILE=your-apple-service-id-mobile
   ```
6. Set the Apple Service ID in your `frontend/.env` file:
   ```env
   VITE_BC_APPLE_ID=your-apple-service-id
   ```
7. You may need to configure backend Apple token verification using the private key.
8. Open `frontend/src/components/SocialLogin.tsx` and set `apple` to `true`:
```tsx
const SocialLogin = ({
  facebook,
  apple = true,
  google = true,
  redirectToHomepage,
  reloadPage,
  className,
  onError,
  onSignInError,
  onBlackListed }: SocialLoginProps) => {
```

#### 3. Facebook Authentication

##### Frontend

To enable Facebook Login:

1. Go to the [Facebook Developers Console](https://developers.facebook.com/apps/).
2. Create a new app and choose **Consumer** as the app type.
3. In the app dashboard, add **Facebook Login** as a product.
4. Under **Facebook Login > Settings**, configure:
   - Your **redirect URI** (e.g., `https://yourdomain.com/facebook/callback`)
   - Your **valid OAuth redirect URIs**
   - Your **app domain**
5. Copy the **App ID** and **App Secret** then set them in your `backend/.env` file:
   ```env
   BC_FACEBOOK_APP_ID=your-facebook-app-id
   BC_FACEBOOK_APP_SECRET=your-facebook-app-secret
   ```
6. Copy the **App ID** and set it in your `frontend/.env` file:
   ```env
   VITE_BC_FB_APP_ID=your-facebook-app-id
   ```
7. Set the app to **Live Mode** to allow login from external users (non-admin/test users).
8. Open `frontend/src/components/SocialLogin.tsx` and set `facebook` to `true`:
```tsx
const SocialLogin = ({
  facebook = true,
  apple,
  google = true,
  redirectToHomepage,
  reloadPage,
  className,
  onError,
  onSignInError,
  onBlackListed }: SocialLoginProps) => {
```

##### Mobile App

For the mobile app, configure Facebook authentication by opening `./mobile/app.json` and setting the following for `react-native-fbsdk-next`:

* `appID` – your Facebook App ID
* `clientToken` – your Facebook client token
* `displayName` – the app name (e.g., `"BookCars"`)
* `scheme` – the custom URL scheme for Facebook login
* `advertiserIDCollectionEnabled` – set to `false`
* `autoLogAppEventsEnabled` – set to `false`
* `isAutoInitEnabled` – set to `true`

Example configuration:

```json
[
  "react-native-fbsdk-next",
  {
    "appID": "FACEBOOK_APP_ID",
    "clientToken": "FACEBOOK_CLIENT_TOKEN",
    "displayName": "BookCars",
    "scheme": "FACEBOOK_SCHEME",
    "advertiserIDCollectionEnabled": false,
    "autoLogAppEventsEnabled": false,
    "isAutoInitEnabled": true
  }
]
```


#### Notes

- Restart the development server after updating any `.env` values.
- On production, restart backend server (bookcars service) and re-deploy the frontend after updating any `.env` values.
- Make sure your OAuth domains are secured with **HTTPS** and match the configured URIs for each provider.
