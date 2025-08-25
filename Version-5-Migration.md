# Version 5

Version 5 introduced several security based rules to replace the [Lipe.JS](https://github.com/lipemat/wp-phpcs/blob/4.4.2/README.md#lipe-sniffs) PHPCS sniff which was removed in version 4.5.0 of wp-phpcs. 

## Migrating
If you are not using the wp-phpcs library with PHPCS, there is nothing to migrate and you can ignore these steps.

1. Remove the `Lipe.JS` rule from your PHPCS config.
2. Add the `dompurify` library to your `package.json`.
   1. Optional to use suggested resolutions for issues detected by the new rules.
3. Remove any dangling `//phpcs:ignore` from the .ts|.js files as they are no longer scanned by PHPCS.
4. Update to version 4.5.0+ of wp-phpcs.