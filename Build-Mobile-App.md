
## Prerequisites

To build the BookCars mobile application, ensure the following tools are installed on your system:

* **Node.js LTS release**
* **Git**
* **eas-cli**: Install this globally using the following command:
```bash
npm i -g eas-cli

```




## Configuration

### Expo and Firebase Setup

1. **Google Services**: Download the `google-services.json` file from your Firebase project and place it in the `./mobile` root directory. This file is mandatory for the build process.
2. **Firebase Credentials**: In the [Expo dashboard](https://expo.dev), navigate to **Credentials > Service Credentials > Google Cloud Messaging Token** and set your Firebase Server key.
3. **Expo Account**: If you do not have an account, create one at [expo.dev](https://expo.dev).
4. **Project Creation**:
* On the Expo dashboard, click **Projects**, then **Create a Project**.
* Name the project **BookCars**.


5. **Project Identification**:
* Copy the **Project ID** from the Expo dashboard.
* Open `./mobile/app.json` and paste the ID into `extra.eas.projectId`.
* Update the `owner` field with your Expo username.


6. **Expo Login**: Authenticate your CLI by running:
```bash
npx expo login
```


7. **Access Token**: Generate an Expo Access Token under **Account Settings > Access Tokens**. Add this to your `api/.env` file:
```text
BC_EXPO_ACCESS_TOKEN=YOUR_EXPO_ACCESS_TOKEN
```



### Environment Variables

Create a file named `.env` in the `./mobile` directory with the following content. Replace placeholder values with your specific configuration:

```text
BC_API_HOST=https://bookcars.ma:4002
BC_DEFAULT_LANGUAGE=en
BC_PAGE_SIZE=20
BC_CARS_PAGE_SIZE=8
BC_BOOKINGS_PAGE_SIZE=8
BC_CDN_USERS=https://bookcars.ma:4002/cdn/bookcars/users
BC_CDN_CARS=https://bookcars.ma:4002/cdn/bookcars/cars
BC_CDN_LICENSES=http://bookcars.ma:4002/cdn/bookcars/licenses
BC_CDN_TEMP_LICENSES=http://bookcars.ma:4002/cdn/bookcars/temp/licenses
BC_SUPPLIER_IMAGE_WIDTH=60
BC_SUPPLIER_IMAGE_HEIGHT=30
BC_CAR_IMAGE_WIDTH=300
BC_CAR_IMAGE_HEIGHT=200
BC_MINIMUM_AGE=21
BC_STRIPE_PUBLISHABLE_KEY=STRIPE_PUBLISHABLE_KEY
BC_STRIPE_MERCHANT_IDENTIFIER=MERCHANT_IDENTIFIER
BC_STRIPE_COUNTRY_CODE=US
BC_BASE_CURRENCY=USD
BC_DEPOSIT_FILTER_VALUE_1=250
BC_DEPOSIT_FILTER_VALUE_2=500
BC_DEPOSIT_FILTER_VALUE_3=750
BC_WEBSITE_NAME=BookCars
BC_GOOGLE_WEB_CLIENT_ID=GOOGLE_WEB_CLIENT_ID
```

| Variable | Description |
| --- | --- |
| `BC_API_HOST` | Replace with your server IP or FQDN. |
| `BC_STRIPE_PUBLISHABLE_KEY` | Your Stripe API key. Use Test Mode for development. |
| `BC_STRIPE_MERCHANT_IDENTIFIER` | The merchant ID registered with Apple for Apple Pay. |
| `BC_STRIPE_COUNTRY_CODE` | Two-letter ISO 3166 code (e.g., US). Required for Stripe. |
| `BC_BASE_CURRENCY` | Three-letter ISO 4217 code (e.g., USD). Required for Stripe. |
| `BC_GOOGLE_WEB_CLIENT_ID` | Follow the [Social Login Setup](https://github.com/aelassas/bookcars/wiki/Social-Login-Setup#mobile-app) guide to obtain this. |


## Production Build Requirements

For production environments, the following changes are required:

1. **Security**: Use HTTPS for the BookCars API.
2. **Plugin Configuration**: Open `./mobile/app.json` and remove the line `"./plugins/usesCleartextTraffic"` from the `plugins` section to disable cleartext traffic.


## Build Instructions

### Initialization

1. Clone the repository:
```bash
git clone https://github.com/aelassas/bookcars.git
```


2. Navigate to the mobile directory and install dependencies:
```bash
cd ./mobile
npm install
```



### Android Builds

* **EAS Build (Hosted)**: To build using the Expo Application Services hosted cloud, run:
```bash
npm run build:android
```


* **Local Build**: Requires macOS or Linux. Ensure Android Studio and openjdk-17 are installed. Set your `ANDROID_HOME` and `JAVA_HOME` environment variables, then run:
```bash
npm run build:android:local
```



### iOS Builds

A **paid Apple Developer account** is required for all iOS build methods.

* **EAS Build (Hosted)**: To build using the EAS hosted service, run:
```bash
npm run build:ios
```


* **Local Build**: Requires macOS with fastlane and CocoaPods installed. Run:
```bash
npm run build:ios:local
```
