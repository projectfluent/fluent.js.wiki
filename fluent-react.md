`fluent-react` provides React bindings for Project Fluent, a localization framework designed to unleash the expressive power of the natural language.

## Overview

`fluent-react` takes advantage of React's Components system and the virtual DOM.  Translations are stored using the Fluent syntax ([FTL][]) and exposed to components via the _provider_ pattern.  `fluent-react` is very 0.x and its API is likely to change.

An example FTL file might look like the following:

```
hello-world = Hello, world!
welcome = Welcome, $username.
```

Localizable elements can be wrapped in `LocalizedElement`:

```javascript
import { LocalizedElement } from 'fluent-react';

<LocalizedElement id="hello-world">
    <p>Hello, world!</p>
</LocalizedElement>
```

The `id` prop should be the unique identifier of the translation.  Any attributes found in the translation will be applied to the wrapped element. You can also pass arguments to the translation as $-prefixed props on
`LocalizedElement`:

```javascript
<LocalizedElement id="welcome" $username={name}>
    <p>{'Welcome, {$username}'}</p>
</LocalizedElement>
```

Notice how in the above example the text content of the `<p>` element is a string expression, not a text node.  It is provided as help for the developer and may be used in the future to extract the source copy. For now, however, it's not used for anything.  By putting the text in a simple string expression we're saving React's cycles: `<p>Welcome, { $username }</p>` would be rendered by React before being passed to `LocalizedElement` where it would be replaced by the translation anyways.

It's also possible to pass React elements as arguments to translations:

```javascript
<LocalizedElement
    id="welcome"
    $linkA={
        <a href="http://example.com/A">A</a>
    }
    $linkB={
        <LocalizedElement id="link-to-b">
            <a href="http://example.com/B">B</a>
        </LocalizedElement>
    }>
    <p>{'Click { $linkA } or { $linkB}.'}</p>
</LocalizedElement>
```

All `<LocalizedElement> components need access to the central localization store so they can subscribe to it.  The `<LocalizationProvider>` component implements the _provider_ pattern known from Redux.  Taking advantage of React's [context][] feature, it makes the translation store available to all localized elements in the app without passing it explicitly.

```javascript
import 'fluent-intl-polyfill';
import negotiateLanguages from 'fluent-langneg';
import { LocalizationProvide } from 'fluent-react';

ReactDOM.render(
  <LocalizationProvider
    locale={negotiateLanguages(navigator.language, ['en-US', 'de'])}
    requestMessages={requestMessages}
  >
    <App />
  </LocalizationProvider>,
  document.getElementById('root')
);
```

`requestMessages` is a function that you have to provide.  It takes a `locale` code and should return a string with FTL messages. It may be async.

Consult the `fluent-react/examples/` directory for examples of how to change languages or integrate with Redux.

[contex]: https://facebook.github.io/react/docs/context.html


## Wrapped components

In principle, `fluent-react` works by wrapping localizable elements in a special element which subscribes to a localization store.

```javascript
<LocalizedElement id="hello">
    <p>Hello, world!</p>
</LocalizedElement>
```

This allows the developer to use any DOM elements and other React Components. The `id` prop should be the unique identifier of the translation.  Any attributes found in the translation will be applied to the wrapped element, which makes it very easy to localize `<input>` elements with placeholders etc.


## Passing arguments

You can also pass arguments to the translation as $-prefixed props on `LocalizedElement`:

```javascript
<LocalizedElement id="hello" $name={name}>
    …
</LocalizedElement>
```

I chose this approach for three reasons: 1) passing props is very idiomatic in React, 2) it consistent with the syntax used by Fluent, and 3) prefixing allows us to avoid conflicts with props which are recognized by `<LocalizedElement>`: `id`, `ref`, `key` etc.  In the future we might want to add more and this seems like a good way to future-proof the design.  OTOH it makes it harder to just pass an existing object as args.  An alternative would be to have a single `args` props which take an object:

```javascript
<LocalizedElement id="hello" args={{name}}>
    …
</LocalizedElement>
```


## Future plans: Extraction

The text content of the wrapped element isn't currently used and serves as help for the developer.  In the future it might be used to extract the source copy. It must be a simple string expression.  For simple translations without interpolations, the following two components yield the same result:

```javascript
<LocalizedElement id="hello">
    <p>Hello, world!</p>
</LocalizedElement>
```

```javascript
<LocalizedElement id="hello">
    <p>{Hello, world!}</p>
</LocalizedElement>
```

For translations with interpolated arguments, only the former syntax is valid:

```javascript
<LocalizedElement id="hello" $name={name}>
    <p>{'Hello, {$name}'}</p>
</LocalizedElement>
```

By putting the text in a simple string expression we're saving React's cycles: `<p>Hello, { $name }</p>` would be rendered by React before being passed to `LocalizedElement` where it would be replaced by the translation anyways.

Because the text content of the `<p>` element isn't used in the runtime, the following is also valid:

```javascript
<LocalizedElement id="hello" $name={name}>
    <p />
</LocalizedElement>
```

As an alternative, there could be an `orig` or `source` prop which takes the source copy:

```javascript
<LocalizedElement id="hello" $name={name} orig="Hello, {$name}">
    <p />
</LocalizedElement>
```


## Future plans: Safe attributes

Right now `fluent-react` doesn't do any sanitization of attributes coming from the translation.

```javascript
<LocalizedElement id="link-to-a">
    <a href="http://example.com/A">A</a>
</LocalizedElement>
```

If the translation contains a `href` attribute, it will be applied to the wrapped `<a>`.  This may or may not be desired.

In the future we might want to allow to specify which attributes can be localized.  We can have good defaults for HTML's DOM, but we'll need more information from the developer when it comes to custom React components.

```javascript
<LocalizedElement id="link-to-a" allow-attrs={['href']}>
    <a href="http://example.com/A">A</a>
</LocalizedElement>
```

```javascript
<LocalizedElement id="share-button" forbid-attrs={['onClick']}>
    <ShareButton onClick={handleClick}>Share</ShareButton>
</LocalizedElement>
```

This could also help with extraction: we'd know which props should be extracted and which shouldn't.


## Future plans: Custom wrappers

`<LocalizedElement>` can be wrapped by the users of the library to create element-specific wrappers:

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

As explained in the README, it's already possible to localize this in `fluent-react` by passing the `<OutboundLink>` elements as arguments to the translation.  If the links text content or `title` attributes need to be localized, you can wrap them in `<LocalizedElement>` before passing as args. This approach works but requires the creation of additional translation identifiers.

Can we devise something similar to L20n's DOM overlays?

If the translation includes HTML-like tags, we could parse it using the `<template>` element and match the resulting DOM tree against the `children` of the wrapped components, in this case, `<p>`:

```javascript
<LocalizedOverlay id="hello" $name={name}>
    <p>
        <a href />
    </p>
</LocalizedOverlay>
```

The HTML parser is very understanding and correctly creates elements that it doesn't know about.  Alternatively, we could use `<LocalizedElement>` with a special `overlay` prop:

```javascript
<LocalizedElement id="hello" $name={name} overlay={true}>
    <p>
        <a href />
    </p>
</LocalizedElement>
```


## Future plans: Extraction from overlays

This is hard because the overlaid elements would normaly be interpolated into the source copy.  A couple of ideas:

  1. Source copy is the first child in the wrapped component.

    ```javascript
    <LocalizedOverlay id="hello" $name={name}>
        <p>
            {'Hello <a>{$name}</a>'}
            <a href />
        </p>
    </LocalizedOverlay>
    ```

  2. Special-purpose component for the source copy.

    ```javascript
    <LocalizedOverlay id="hello" $name={name}>
        <SourceMessage>
            {'Hello <a>{$name}</a>'}
        </SourceMessage>
        <p>
            <a href />
        </p>
    </LocalizedOverlay>
    ```

  3. Source copy is a prop.

    ```javascript
    <LocalizedElement id="hello" $name={name} orig="Hello <a>{$name}</a>">
        <p>
            <a href />
        </p>
    </LocalizedElement>
    ```

Here's what the real-life example from above could look like:

```javascript
<LocalizedElement id="about-bound-terms">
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
</LocalizedElement>
```


## LocalizationProvider

  - It should take an array of `locales` not a single `locale`.

  - `requestMessages` should be renamed to `requestBundles` (?) and return an array of FTL resources.


## LocalizedElement

  - Can it cache the `message`?

  - Can it request a fallback from the provider if the `message` doesn't exist? Async?