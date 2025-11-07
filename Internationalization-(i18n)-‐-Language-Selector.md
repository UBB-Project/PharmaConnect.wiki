# Description
This feature adds internationalization to the application, allowing the UI to switch dynamically between English and Romanian. The default language is English. Users can select their preferred language using a dropdown menu located on the left side of the header.

This ensures a more global-friendly UI and sets the foundation for adding additional languages in the future.

## Implementation Details:

* Integrated react-i18next for seamless translation management.

* Existing labels from the develop branch were converted to translation keys for consistency.

* Added a language selector dropdown in Header.jsx with the following behavior:

> * Select a language → UI updates dynamically without page reload.

> * Fallback language: English, used if a translation key is missing.

> * Supports lazy-loading translation files via i18next-http-backend.

* Translation files structure
* * `/public/locales/en.json` – English translations
* * `/public/locales/ro.json` – Romanian translations

## Usage Instructions:

* Locate the language dropdown on the left side of the header.

* Select either English or Romanian.

* Observe that all UI labels and text content update automatically.

## Testing Checklist:

* Default language should be English on the first load.

* Changing the language should update all translated labels in the UI.

* Verify that labels that existed on the develop branch are now fully translated.

## Developer Notes: Adding More Words and Languages

To add more translations or support additional languages:

### 1. Translation files:

 * Located in `/public/locales/`.

 * Example: /public/locales/en.json and /public/locales/ro.json.

 * Add new key-value pairs for any new text to translate.

### 2. Adding a new language:

* Create a new JSON file for the language, e.g.,` /public/locales/es.json` for Spanish.

* Copy the existing translation files and provide translations for each key.

* Add the new language code to your i18n configuration (i18n.js) under fallbackLng or supported languages array.

* Update the language dropdown in Header.jsx to include the new language.

### 3. Translation usage in components:
`import { useTranslation } from 'react-i18next';`
 
`const { t } = useTranslation();`
 
`<h1>{t('header.title')}</h1>`


## References / Files Changed

`Header.jsx` – language dropdown

`i18n.js`– i18next configuration

`/public/locales/en.json` – English translations

`/public/locales/ro.json` – Romanian translations