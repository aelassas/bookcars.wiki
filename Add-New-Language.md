This guide explains which languages BookCars supports and how to add support for a new language across all parts of the application: Backend, Admin Panel, Frontend, and Mobile App.

> [!NOTE]
> All language codes must follow the [ISO 639-1 standard](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) (e.g., `en` for English, `fr` for French, `de` for German, `es` for Spanish).

## Supported Languages

BookCars comes with built-in support for the following languages:

| Language | Code | Label |
|----------|------|-------|
| English  | `en` | English  |
| French   | `fr` | Français |
| Spanish  | `es` | Español  |
| German   | `de` | Deutsch  |
| Portuguese (European) | `pt` | Português |
| Italian  | `it` | Italiano |
| Chinese (Simplified) | `zh` | 中文 |
| Japanese | `ja` | 日本語 |

English is the default language (`DEFAULT_LANGUAGE`, configurable with `VITE_BC_DEFAULT_LANGUAGE` in the Admin Panel and Frontend, and `BC_DEFAULT_LANGUAGE` in the Backend and Mobile App). The Mobile App uses the device language when it is supported, otherwise the default language.

To add a new language, follow the instructions below. Use an existing language (for example `de`) as a reference: the new language must define **exactly the same translation keys** as English.

> [!TIP]
> In the examples below, replace `<code>` with your ISO 639-1 code (e.g., `da`).

### Backend
1. Add the new language [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) to the `LANGUAGES` setting in `backend/src/config/env.config.ts`.
2. Create a new file `<code>.ts` in the `backend/src/lang` folder (copy `en.ts` and translate the values) and export your translations from it.
3. Import and register your translations in `backend/src/lang/i18n.ts`.
4. To format dates in booking confirmation emails in the user's language, map the language code to a locale (e.g., `de` → `de-DE`) in the `locales` map of the `confirm` function in `backend/src/controllers/bookingController.ts`.

> [!NOTE]
> Location and country names are stored per language in the database. Missing values for a newly supported language are created automatically from the existing ones at startup.

### Admin Panel
1. Add the new language [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and its label in the `LANGUAGES` setting in `admin/src/config/env.config.ts`:
   ```ts
   { code: '<code>', label: '<Language name>' }
   ```
2. Add a `<code>: { ... }` block next to the `en`, `fr`, and `es` blocks in every file of `admin/src/lang/*.ts` (including `tos.ts`).
3. Add the date, UI component, and scheduler locales:
   * `admin/src/utils/dateLocale.ts`: return the [date-fns locale](https://date-fns.org/docs/I18n) of the new language in `getDateLocale`. Add 24-hour time formatting rules for the new language if required.
   * `admin/src/main.tsx`: add the MUI locales (`@mui/material/locale`, `@mui/x-date-pickers/locales` and `@mui/x-data-grid/locales`) of the new language, e.g. `deDE`.
   * `admin/src/components/VehicleScheduler.tsx`: add the scheduler labels in `getTranslations`.

### Frontend

1. Add the new language [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes), its country code (used for the flag) and its label in the `LANGUAGES` setting in `frontend/src/config/env.config.ts`:
   ```ts
   { code: '<code>', countryCode: '<country code>', label: '<Language name>' }
   ```
2. Add a `<code>: { ... }` block next to the `en`, `fr`, and `es` blocks in every file of `frontend/src/lang/*.ts` (including `tos.ts`, `privacy.ts` and `cookie-policy.ts`).
3. Add the date, UI component, and payment locales:
   * `frontend/src/utils/dateLocale.ts`: return the date-fns locale of the new language in `getDateLocale`. Add 24-hour time formatting rules for the new language if required.
   * `frontend/src/main.tsx`: add the MUI locales of the new language. If `VITE_BC_SET_LANGUAGE_FROM_IP` is enabled, map country codes to the new language (e.g., `['DE', 'AT', 'CH']` → `de`).
   * `frontend/src/services/PayPalService.ts`: map the new language to a PayPal locale in `getLocale` (e.g., `de` → `de_DE`), defaulting to `en_US`.

### Mobile App

1. Add the new language [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and its label in the `LANGUAGES` constant in `mobile/config/env.config.ts`.
2. Create a new file `<code>.ts` in the `mobile/lang` folder (copy `en.ts` and translate the values) and export your translations from it.
3. Import and register your translations in `mobile/lang/i18n.ts`.
4. Add the language code to `supportedLanguages` in `getDefaultLanguage` in `mobile/services/UserService.ts`, so that it is selected automatically when it matches the device language.
5. Add the date and filter locales:
   * `mobile/utils/dateLocale.ts`: return the date-fns locale of the new language in `getDateLocale`. Add 24-hour time formatting rules for the new language if required.
   * `mobile/utils/helper.ts`: add a localized label string for the deposit filter option in `getDepositFilterValue`.

### Plurals and Grammar

Some labels are constructed dynamically in code and not only in translation files:

* Plural suffixes for count values (such as days) use `getDaysPluralSuffix` in `admin/src/utils/helper.ts`, `frontend/src/utils/helper.ts`, and `mobile/utils/helper.ts` (e.g., appending `Tag`/`Tage` for German).
* Tooltip labels such as `SEATS_TOOLTIP_1`/`SEATS_TOOLTIP_2` and `DOORS_TOOLTIP_1`/`DOORS_TOOLTIP_2` use prefix/suffix patterns defined in translation files.
* French-specific agreement, gender suffixes (`Inclus`/`Incluse`, `Indisponible`/`Indisponible(s)`), and punctuation rules are handled by `isFrench` in `packages/bookcars-helper/index.ts`. Other languages use standard rules.

### Check Your Changes

1. Make sure the new language defines the exact same translation keys as English in every translation file.
2. Check the types and linting in each project:
   ```bash
   cd backend && npm run lint && npx tsc --noEmit
   cd admin && npm run lint && npx tsc --noEmit
   cd frontend && npm run lint && npx tsc --noEmit
   cd mobile && npm run lint && npx tsc --noEmit
   ```
3. Run the backend language parity test:
   ```bash
   cd backend && npm test -- __tests__/lang.test.ts --coverage=false
   ```
   Ensure your new language is included in `backend/__tests__/lang.test.ts`.
4. Start the applications, switch to the new language, and inspect date formats, UI pickers, tooltips, and email notifications.

> [!CAUTION]
> If you use machine translation, have the legal pages (Terms of Service, Privacy Policy, and Cookie Policy) reviewed by a legal professional or native speaker before going to production.
