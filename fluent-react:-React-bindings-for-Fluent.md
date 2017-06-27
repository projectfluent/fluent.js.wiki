`fluent-react` provides React bindings for Project Fluent, a localization framework designed to unleash the expressive power of the natural language.

## Overview of the current design

`fluent-react` takes advantage of React's Components system and the virtual DOM.  Translations are stored using the Fluent syntax ([FTL][]) and exposed to components via the _provider_ pattern.  `fluent-react` is very 0.x and its API is likely to change.

An example FTL file might look like the following:

```
hello-world = Hello, world!
welcome = Welcome, { $username }.
```

Localizable elements can be wrapped in `Localized`:

```javascript
import { Localized } from 'fluent-react';

<Localized id="hello-world">
    <p>Hello, world!</p>
</Localized>
```

The `id` prop should be the unique identifier of the translation.  Any attributes found in the translation will be applied to the wrapped element. You can also pass arguments to the translation as `$`-prefixed props on
`Localized`:

```javascript
<Localized id="welcome" $username={name}>
    <p>{'Welcome, { $username }'}</p>
</Localized>
```

Notice how in the above example the text content of the `<p>` element is a string expression, not a text node.  It is provided as help for the developer and may be used in the future to extract the source copy. For now, however, it's not used for anything.  See _Extraction_ below for details.

It's also possible to pass React elements as arguments to translations:

```javascript
<Localized
    id="welcome"
    $linkA={
        <a href="http://example.com/A">A</a>
    }
    $linkB={
        <Localized id="link-to-b">
            <a href="http://example.com/B">B</a>
        </Localized>
    }>
    <p>{'Click { $linkA } or { $linkB}.'}</p>
</Localized>
```

All `<Localized>` components need access to the central localization store so they can subscribe to it.  The `<LocalizationProvider>` component implements the _provider_ pattern known from Redux.  Taking advantage of React's [context][] feature, it makes the translation store available to all localized elements in the app without passing it explicitly.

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

Consult the `fluent-react/examples/` directory for examples of how to change languages or integrate with Redux.

[FTL]: http://projectfluent.io/fluent/guide
[context]: https://facebook.github.io/react/docs/context.html


## Wrapped components

In principle, `fluent-react` works by wrapping localizable elements in a special element which subscribes to a localization store.

```javascript
<Localized id="hello">
    <p>Hello, world!</p>
</Localized>
```

This allows the developer to use any DOM elements and other React Components. The `id` prop should be the unique identifier of the translation.  Any attributes found in the translation will be applied to the wrapped element, which makes it very easy to localize `<input>` elements with placeholders etc.


## Passing arguments

You can also pass arguments to the translation as `$`-prefixed props on `Localized`:

```javascript
<Localized id="hello" $username={name}>
    …
</Localized>
```

I chose this approach for three reasons: 1) passing props is very idiomatic in React, 2) it consistent with the syntax used by Fluent, and 3) prefixing allows us to avoid conflicts with props which are recognized by `<Localized>`: `id`, `ref`, `key` etc.  In the future we might want to add more and this seems like a good way to future-proof the design.  OTOH it makes it harder to just pass an existing object as args.  An alternative would be to have a single `args` props which take an object:

```javascript
<Localized id="hello" args={{username: name}}>
    …
</Localized>
```