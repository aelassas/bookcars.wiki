
## Prerequisites

* **Expo Account**: Create an account at [expo.dev](https://expo.dev) if you do not already have one.
* **Expo Login**: Navigate to the `./mobile` directory and run the following command to log in:
```bash
npx expo login

```


* **Project Creation**:
1. Log in to the [Expo dashboard](https://expo.dev).
2. Select **Projects** and click **Create a Project**.
3. Name the project **BookCars** and click **Create**.


* **Project ID Configuration**:
1. Copy the **Project ID** from your new BookCars project on the Expo dashboard.
2. Open `./mobile/app.json`.
3. Paste the ID into the `extra.eas.projectId` field.




## Configuration

To configure the mobile application, create a `.env` file in the `./mobile` directory. Use the following template and replace the placeholder values with your specific configuration.

### Environment Variables Template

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

### Key Descriptions

| Variable | Description |
| --- | --- |
| `BC_API_HOST` | Replace with your server IP, hostname, or FQDN. |
| `BC_STRIPE_PUBLISHABLE_KEY` | Your Stripe API key. Use Test Mode for development. |
| `BC_STRIPE_MERCHANT_IDENTIFIER` | The merchant ID registered with Apple for Apple Pay. |
| `BC_STRIPE_COUNTRY_CODE` | Two-letter ISO 3166 code (e.g., US). Required for Stripe. |
| `BC_BASE_CURRENCY` | Three-letter ISO 4217 code (e.g., USD). Required for Stripe. |
| `BC_GOOGLE_WEB_CLIENT_ID` | Follow the [Social Login Setup](https://github.com/aelassas/bookcars/wiki/Social-Login-Setup#mobile-app) guide to obtain this. |


## Setup and Installation

1. **Demo Database**: Install the demo database by following the [official instructions](https://github.com/aelassas/bookcars/wiki/Demo-Database).
2. **Backend Configuration**: Configure the `./backend` directory according to the [Run from Code](https://github.com/aelassas/bookcars/wiki/Run-from-Code) documentation.
3. **Start Backend**:
```bash
cd ./backend
npm run dev
```




## Running the Mobile App

> [!IMPORTANT]
> The mobile application cannot run using the standard Expo Go client because it relies on native modules (including Google Sign-In). You must use a custom development build or a native build via Android Studio or Xcode.

### Android

To run on an Android emulator or physical device:

```bash
cd ./mobile
npm install
npm run android
```

### iOS

To run on an iOS simulator or physical device:

```bash
cd ./mobile
npm install
npm run ios
```


## Push Notifications

To enable push notifications for BookCars, follow these steps:

1. Download the `google-services.json` file from your Firebase project.
2. Place the file in the `./mobile` root directory.
3. Ensure the path is correctly set in `./mobile/app.json` under the `googleServicesFile` key.
4. Generate a new private key in the [Firebase Console](https://console.firebase.google.com/).
5. Upload the JSON key to your [Expo dashboard](https://expo.dev/).


## Running iOS on macOS

For specific steps regarding macOS environments and local scripts, refer to the [ios.sh](https://github.com/aelassas/bookcars/blob/main/mobile/ios.sh) file in the repository.

