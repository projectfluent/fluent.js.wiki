The `useLocalization ` hook can be used to get a reference to the current [[ReactLocalization]] instance, for example in order to format a translation with the imperative `getString` API.

```js
let {l10n} = useLocalization();
alert(l10n.getString("hello"));
```