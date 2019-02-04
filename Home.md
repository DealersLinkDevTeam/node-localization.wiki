# [Installation](#installation)
<a name="installation"></a>

```shell
npm install @dealerslink/node-localization
```

# [Usage](#usage)
<a name="usage"></a>

```js
const Localize = require('@dealerslink/node-localization');
const i18n = new Localize({
  'en': {
    'TestKey': 'Test'
  },
  'es': {
    'TestKey': 'Prueba'
  }
});

console.log(i18n.tr('TestKey'));
```

# [API Reference](#api)
<a name="api"></a>

## Localize constructor(dictionaries, defaultLang) &#x27fe; instanceof Localize
Create an instance of Localize with the dictionaries provided and using the default language. If no default language is provided then `'en'` will be used.

## Localize isLanguageAvailable(lang) &#x27fe; boolean
Returns a boolean regarding the availability of a dictionary for the provided `lang`.

## Localize sanitizeLanguageCode(lang) &#x27fe; string
Sanitizes a the `lang` provided to only the first two characters of a string. If a non-string value for `lang` is provided then `'en'` is returned.

## Localize setDefaultLanguage(lang) &#x27fe; string
Sets the default language to the `lang` provided after sanitization. If no dictionary for the `lang` is available, then an error is thrown.

## Localize listLanguages &#x27fe; Array<string>
Returns an Array of the available dictionary languages.

## Localize loadDictionary(lang, dictionary)
Loads and overwrites dictionary entries for the given `lang`. Existing key values are overwritten by values loaded.

## Localize tr(key, lang) &#x27fe; string
Returns the translations provided for a given key of the `lang` provided. If no `lang` is provided or is not available, then the default language is used. If the key does not exist in the dictionary, then an empty string is returned.
