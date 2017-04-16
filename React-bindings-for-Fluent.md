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


## Future plans: Extraction

The text content of the wrapped element isn't currently used and serves as visual help for the developer.  In the future it might be used to extract the source copy.  It must be a simple string expression.  For simple translations without interpolations, the following two components yield the same result:

```javascript
<Localized id="hello">
    <p>Hello, world!</p>
</Localized>
```

```javascript
<Localized id="hello">
    <p>{'Hello, world!'}</p>
</Localized>
```

For translations with interpolated arguments, only the latter syntax is valid:

```javascript
<Localized id="hello" $username={name}>
    <p>{'Hello, { $username }'}</p>
</Localized>
```

By putting the text in a simple string expression we're saving React's cycles: `<p>Hello, { name }</p>` would be evaluated by React before being passed to `Localized` where it would be replaced by the translation.  It also isn't the proper Fluent syntax for this message as external arguments need to be prefixed with a `$` in FTL.  Lastly there's a naming mismatch between the JSX variable `name` and the Fluen argument `username`.

Because the text content of the `<p>` element isn't used in the runtime, the following is also valid:

```javascript
<Localized id="hello" $username={name}>
    <p />
</Localized>
```

As an alternative, there could be an `orig` or `source` prop which takes the source copy:

```javascript
<Localized id="hello" $username={name} orig="Hello, {$name}">
    <p />
</Localized>
```

### Discussion

Is there a way to use regular JSX as localized contents and make the extraction smarter?  Something like the following would look more familiar to React developers:

```javascript
<Localized id="hello" $username={name}>
    <p>Hello, { name }</p>
</Localized>
```

Putting `<p>Hello, { name }</p>` as the content looks good on paper and it makes it such this content can be used as an ultimate fallback, but it has a number of shortcomings:

  - `{ name }` is evaluated before the localization logic happens.  If you have `<p>Hello, { name.toUpperCase() }</p>`, `toUpperCase` will be called before the element makes it to `<Localized>`.  `<Localized>` will then replace the content with the translation and hand it off to React for rendering. So the rendering happens only once but the descendant elements are evaluated nonetheless.

  - `{ name }` is not the proper Fluent syntax for this message; it should be `{ $username }`.  It's a coincidence that JSX also uses braces for interpolated expressions.  We could probably solve this by additional logic in the extraction tool.

  - If the message needs plurals in the source language, you can't express them in JSX, and you need the Fluent syntax.  Same with variables which need to be passed through Fluent's number or date formatting.  These could be special-cases that require the use of simple string expressions.

  - It may be misleading: it's regular JSX so developers might be tempted to put more logic in it; think `{items.map(item => <MyItem>{item}</MyItem>) }`.


## Future plans: Safe attributes

Right now `fluent-react` doesn't do any sanitization of attributes coming from the translation.

```javascript
<Localized id="link-to-a">
    <a href="http://example.com/A">A</a>
</Localized>
```

If the translation contains a `href` attribute, it will be applied to the wrapped `<a>`.  This may or may not be desired.

In the future we might want to allow to specify which attributes can be localized.  We can have good defaults for HTML's DOM, but we'll need more information from the developer when it comes to custom React components.

```javascript
<Localized id="link-to-a" allow-attrs={['href']}>
    <a href="http://example.com/A">A</a>
</Localized>
```

```javascript
<Localized id="share-button" forbid-attrs={['onClick']}>
    <ShareButton onClick={handleClick}>Share</ShareButton>
</Localized>
```

This could also help with extraction: we'd know which props should be extracted and which shouldn't.


## Future plans: Custom wrappers

`<Localized>` can be wrapped by the users of the library to create element-specific wrappers:

```javascript
<LocalizedP id="hello" />
    {'Hello, world!'}
</LocalizedP>
```

```javascript
<LocalizedSpan id="hello">
    {'Hello, world!'}
</LocalizedSpan>
```

This could be used to easily define allowed and forbidden attributes for custom components.


## Future plans: Overlays

Given the following traditional HTML, how might we localize it with `fluent-react`?

```html
<p>
    By using out product, you are bound by <OutboundLink
    to="https://www.google.com/intl/en/policies/terms" target="_blank">Google’s Terms
    of Service</OutboundLink>.  Consult <OutboundLink
    to="https://www.google.com/policies/privacy" target="_blank">Google Privacy
    Policy</OutboundLink> for more information.
</p>
```

As explained in the README, it's already possible to localize this in `fluent-react` by passing the `<OutboundLink>` elements as arguments to the translation.  If the links text content or `title` attributes need to be localized, you can wrap them in `<Localized>` before passing as args. This approach works but requires the creation of additional translation identifiers.

Can we devise something similar to [L20n's DOM overlays][]?

If the translation includes HTML-like tags, we could parse it using the `<template>` element and match the resulting DOM tree against the `children` of the wrapped components, in this case, `<p>`:

```javascript
<LocalizedOverlay id="hello" $username={name}>
    <p>
        <a href />
    </p>
</LocalizedOverlay>
```

The HTML parser is very understanding and correctly creates elements that it doesn't know about.  Alternatively, we could use `<Localized>` with a special `overlay` prop or maybe we could infer from the children if we need to run the overlay logic.

```javascript
<Localized id="hello" $username={name} overlay={true}>
    <p>
        <a href />
    </p>
</Localized>
```

[L20n's DOM overlays]: https://github.com/l20n/spec/blob/master/dom-overlays.markdown


## Future plans: Extraction from overlays

This is hard because the overlaid elements would normally be interpolated into the source copy.  A couple of ideas:

  1. Source copy is the first child in the wrapped component.

    ```javascript
    <LocalizedOverlay id="hello" $username={name}>
        <p>
            {'Hello <a>{ $username }</a>'}
            <a href />
        </p>
    </LocalizedOverlay>
    ```

  2. Special-purpose component for the source copy.

    ```javascript
    <LocalizedOverlay id="hello" $username={name}>
        <SourceMessage>
            {'Hello <a>{ $username }</a>'}
        </SourceMessage>
        <p>
            <a href />
        </p>
    </LocalizedOverlay>
    ```

  3. Source copy is a prop.

    ```javascript
    <Localized id="hello" $username={name} orig="Hello <a>{ $username }</a>">
        <p>
            <a href />
        </p>
    </Localized>
    ```

Here's what the real-life example from above could look like:

```javascript
<Localized id="about-bound-terms">
    <p>
        {`
            By using our product, you are bound by
            <OutboundLink>Google’s Terms of Service</OutboundLink>.
            Consult <OutboundLink>Google Privacy Policy</OutboundLink>
            for more information.
        `}
        <OutboundLink to="https://www.google.com/intl/en/policies/terms" target="_blank" />
        <OutboundLink to="https://www.google.com/policies/privacy" target="_blank" />
    </p>
</Localized>
```


## LocalizationProvider

  - In order to support async fallback we need `messages` to be an async iterable which in turn requires a different syntax in `getMessageContext`: `for await (… of …)`. We might end up with a separate class, `AsyncLocalization` in order to support this.


## Localized

  - Can it cache its `message`?
  - Can it request a fallback from the provider if the `message` doesn't exist? Async?
  - Perhaps format the message in `componentWillReceiveProps` and store it in the `<Localized>`'s state?