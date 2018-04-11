Individual Fluent packages are available on npm under their names.  On this page, `package-name` is used as a placeholder for the actual name. In practice, it will be `fluent`, `fluent-syntax`, `fluent-react` etc.

### Setup

To publish new versions, log in to npm with `npm login`.

### Version numbers

For patch releases, where only the `Z` in `X.Y.Z` changes, choose `Z` as `max(current Z of fluent-syntax (JS), current Z of fluent.syntax (Python)) + 1`.

### Publishing new versions

 1. Change the current directory.

        $ cd package-name

 1. Update `package.json` and `CHANGELOG.md`.
 1. Commit and push.

        $ git commit -m "package-name X.Y.X"
        $ git push

 1. [Draft a new release](https://github.com/projectfluent/fluent.js/releases/new) on GitHub.

    - Use `package-name@X.Y.Z` for the tag name.
    - Use `package-name X.Y.Z (Month DD, YYYY)` for the release title.
    - Copy the relevant part of the CHANGELOG.
    - Check the pre-release checkbox.

 1. Publish (still in the `package-name` directory).

        $ make clean && make dist
        $ npm publish

 1. (Only if publishing an older version from a branch) Add the `latest` tag to the latest mainline version. For instance, if publishing a `0.4.x` version, make sure the newest `0.6.x` version is tagged as `latest`:

        $  npm dist-tag add fluent@0.6.3 latest