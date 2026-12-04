If you know a language that Scoutmaster is not already localized in, first check the [issues tab](https://github.com/16423-Storm/Scoutmaster-React/issues) to see if anyone else is already localizing that language, if not, make an issue with the localization label, then follow the steps below:

_First, before we go on, please understand that right now, Scoutmaster only supports languages that read from left to right, no right to left languages yet..._

1. Create a copy of en.json from Scoutmaster\src\assets\localization\en.json

2. Rename that copy to the [two letter code](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) of that language

3. Replace the English with the language of your choice **DO NOT CHANGE THE KEYS, ONLY THE CONTENT**, for example:

**ENGLISH:**

```json
"cancel": "Cancel",
"continue": "Continue",
```

**FRENCH:**

```json
"cancel": "Annuler",
"continue": "Continuer",
```

4. After this point, you have already done all the hard work, and we can take it from here, but you can even do the last little bit if you like, otherwise, skip to step 9. To start the last little bit, go to Scoutmaster\src\assets\scripts\localization.ts and

5. Add an import for your new json

```typescript
import en from "../localization/en.json";
import fr from "../localization/fr.json";
```

6. Add your language to the supported languages variable

```typescript
const supportedLanguages = ["en", "fr"];
```

7. Add your language to the initialization as well

```typescript
i18n.use(initReactI18next).init({
    lng: defaultLanguage,
    fallbackLng: "en",
    resources: {
        en: { translation: en },
        fr: { translation: fr },
    },
    interpolation: {
        escapeValue: false,
    },
});
```

8. Add your language here too, and add the correct country code for it.

```typescript
export const languages = [
    { code: "en", label: "EN", flag: "GB" },
    { code: "fr", label: "FR", flag: "FR" },
];
```

9. Once you are done, just follow the same process as usual by making a pull request, and it will be read over by one of our coders, if approved, it will be put in.
