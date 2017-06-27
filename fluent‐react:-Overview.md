`fluent-react` provides React bindings for Project Fluent, a localization framework designed to unleash the expressive power of the natural language.

`fluent-react` takes advantage of React's Components system and the virtual DOM.  Translations are stored using the Fluent syntax ([FTL](http://projectfluent.io/fluent/guide)) and exposed to [`Localized`](https://github.com/projectfluent/fluent.js/wiki/fluent%E2%80%90react:-The-Localized-Component) components via the _provider_ pattern.

An example FTL file might look like the following:

```
hello-world = Hello, world!
welcome = Welcome, { $username }.
```


## Wrapped components

In principle, `fluent-react` works by wrapping localizable elements in [`Localized`](https://github.com/projectfluent/fluent.js/wiki/fluent%E2%80%90react:-The-Localized-Component), a special element which subscribes to a localization store.

```javascript
<Localized id="hello">
    <p>Hello, world!</p>
</Localized>
```

This allows the developer to use any DOM elements and other React Components. The `id` prop should be the unique identifier of the translation.

All `<Localized>` components need access to an instance of the `Localization`
class, the central localization store to which they subscribe.  The
[`<LocalizationProvider>`](https://github.com/projectfluent/fluent.js/wiki/fluent%E2%80%90react:-LocalizationProvider) component implements the _provider_ pattern known from
Redux.  Taking advantage of React's [context](https://facebook.github.io/react/docs/context.html) feature, it makes translations available to all localized elements in the app without passing them explicitly.


## A complete example

```javascript
import 'fluent-intl-polyfill';
import negotiateLanguages from 'fluent-langneg';
import { MessageContext } from 'fluent';
import { LocalizationProvider } from 'fluent-react';

const MESSAGES_ALL = {
    'fr': 'title = Salut le monde !',
    'en-US': 'title = Hello, world!',
    'pl': 'title = Witaj świecie!'
};

export function* generateMessages(userLocales) {
    // Choose locales that are best for the user.
    const currentLocales = negotiateLanguages(
        userLocales,
        ['fr', 'en-US', 'pl'],
        { defaultLocale: 'en-US' }
    );

    for (const locale of currentLocales) {
        const cx = new MessageContext(locale);
        cx.addMessages(MESSAGES_ALL[locale]);
        yield cx;
    }
}

ReactDOM.render(
    <LocalizationProvider messages={generateMessages(navigator.languages)}>
        <App />
    </LocalizationProvider>,
    document.getElementById('root')
);
```

Consult the `examples/` directory for examples of how to fetch translations
asynchronously, change languages or integrate with Redux.