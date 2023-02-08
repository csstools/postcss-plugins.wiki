We're very mindful of the impact that major releases have, which is why we're trying to keep the changes well documented, well thought out and establish a good way to move forward.

As a quick summary, we're trying to achieve the following:

## Closest to spec

> A polyfill should be indistinguishable from the native behavior

This has been our motto for a while! We've seen that specs rarely change, but they do! And also, over time, some plugins got some features that were not spec-compliant. We've closely reviewed plugins and made corrections where needed.

## Removing old CDN links

Back when all of the plugins were moved to the monorepo ([see announcement](https://github.com/csstools/postcss-plugins/discussions/75)) we've been enforcing a consistent style among the plugins, both in terms of code style but also in file organization. This meant that links from `unpkg` hinted within plugins that require browser polyfills would have stopped working. To avoid creating more breaking changes, we had some scripts to copy to the old placement.

This script has now been removed so you will need to use the new locations if you rely on the old ones.

## Disabling plugins by default that require a browser polyfill

As hinted [back in January](https://github.com/csstools/postcss-plugins/blob/main/plugin-packs/postcss-preset-env/CHANGELOG.md#721-january-12-2022), we're no longer enabling plugins that require a browser polyfill by default. We've seen that the PostCSS plugins are "expected" to just work and that it wasn't obvious that a separate browser polyfill was also needed. In reality those polyfills were _almost_ never bundled and the feature _almost_ never worked.

The end result of changing this default is that a minimal config of `postcss-preset-env` is more correct and will work better for more users.

## Removing side effects from plugins

We want you to be able to remove/disable any plugin from `postcss-preset-env` if the feature is sufficiently supported in browsers.
Some plugins however had sub features which were not a polyfill.

The most notable are `importFrom` and `exportTo`. We discussed this in detail here: [replacement for `importFrom` and `exportTo`](https://github.com/csstools/postcss-plugins/discussions/192).

We do value those sub features but we think they are worthy of dedicated plugins and should be kept separate from `postcss-preset-env`.

We created three plugins that we think have more potential in the long run:

- [PostCSS Design Tokens](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-design-tokens#readme) to "import" bits of CSS.
- [PostCSS Extract](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-extract#readme) to "export" bits of CSS.
- [PostCSS Global Data](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-global-data#readme) to "inject" CSS into the PostCSS execution context, allowing plugins to access it but then removing it from the output.

[See an example of `postcss-extract` to replace `exportTo`](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8#exportto-removal)

## Removing per-package CLI

There were some plugins that had CLI packages distributed and some that didn't, we remediated that by creating a [global CLI](https://github.com/csstools/postcss-plugins/tree/main/cli/csstools-cli). While we don't recommend using the CLI as part of any pipeline, it's definitely useful when trying to quickly debug or demonstrate something.

We've removed those outliers that still kept an independent CLI so if you were relying on that, you should now migrate to use [@csstools/csstools-cli](https://www.npmjs.com/package/@csstools/csstools-cli).

## Impacted plugins

The following plugins have been impacted:

* [PostCSS Preset Env](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-preset-env-breaking-changes)
* [PostCSS Blank Pseudo](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-blank-pseudo-breaking-changes)
* [PostCSS Custom Media](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-custom-media-breaking-changes)
* [PostCSS Custom Properties](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-custom-properties-breaking-changes)
* [PostCSS Custom Selectors](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-custom-selectors-breaking-changes)
* [PostCSS Focus Visible](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-focus-visible-breaking-changes)
* [PostCSS Focus Within](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-focus-within-breaking-changes)
* [PostCSS Has Pseudo](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-has-pseudo-breaking-changes)
* [PostCSS Logical](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-logical-breaking-changes)
* [PostCSS Nesting](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#postcss-nesting-breaking-changes)
* [Prefers Color Scheme](https://github.com/csstools/postcss-plugins/wiki/PostCSS-Preset-Env-8/#prefers-color-scheme-breaking-changes)

### PostCSS Preset Env breaking changes

#### `enableClientSidePolyfills` now defaults to `false` as opposed to `true`.

This disables by default the following plugins:

* [PostCSS Blank Pseudo](https://github.com/csstools/postcss-plugins/tree/main/plugins/css-blank-pseudo)
* [PostCSS Focus Visible](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-focus-visible)
* [PostCSS Focus Within](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-focus-within)
* [PostCSS Has Pseudo](https://github.com/csstools/postcss-plugins/blob/main/plugins/css-has-pseudo)
* [Prefers Color Scheme Query](https://github.com/csstools/postcss-plugins/blob/main/plugins/css-prefers-color-scheme)

These plugins require browser polyfills and transform your CSS in ways that make you dependent on the browser polyfill.
As these plugins are rarely used and can appear to break your CSS, we prefer to have these disabled by default.

##### How to migrate

If you did rely on plugins that need a client-side polyfill, you must now pass the option `enableClientSidePolyfills` as `true` as opposed to not needing to pass it:

```diff
postcssPresetEnv({
+  enableClientSidePolyfills: true
});
```

#### `importFrom` and `exportTo` plugin options were removed.

This affects the following plugins:

* [PostCSS Custom Media](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-custom-media)
* [PostCSS Custom Properties](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-custom-properties)
* [PostCSS Custom Selectors](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-custom-selectors)

##### How to migrate

If you used the `importFrom` or `exportTo` plugin options you will need to refactor your code so that you no longer rely on those sub-features.

We also recommend the usage of [PostCSS Global Data](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-global-data#readme) where `importFrom` was used. This plugin allows you to inject data from any source so the plugins have the data they need to generate media queries, custom properties, or custom selectors. It needs to run before PostCSS Preset Env for it to work.

#### [PostCSS Env Function](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-env-function) was removed from `postcss-preset-env`

This plugin didn't actually polyfill a native feature.

##### How to migrate

If you used the `env()` function in CSS with custom properties you will need to refactor your code so that you no longer rely on this feature. Alternatively, you can still use the plugin by installing it separately and adding it to your list of plugins manually so it always runs. However, do note that the plugin is not maintained anymore and is officially deprecated.

--------------------------

### PostCSS Blank Pseudo breaking changes

The internal CLI exposed by the package has been removed in favor of the [global CLI](https://github.com/csstools/postcss-plugins/tree/main/cli/csstools-cli).

The old CDN URLs have been removed.

The browser polyfill has updated the initialization which means you need to update how it's called.

Generated CSS is now also different since it prepends `js-blank-pseudo` to the document on initialization so CSS doesn't start applying till then.

#### How to migrate

- Re-build your CSS with the new version of the library.
- If you use a CDN URL, please update it.

```diff
- <script src="https://unpkg.com/css-blank-pseudo/browser"></script>
- <script src="https://unpkg.com/css-blank-pseudo/browser.min"></script>
+ <script src="https://unpkg.com/css-blank-pseudo/dist/browser-global.js"></script>
```

```diff
- cssBlankPseudo(document)
+ cssBlankPseudoInit()
```

```diff
- cssBlankPseudo({
-  attr: false,
-  className: 'blank'
- })
+ cssBlankPseudoInit({
+  replaceWith: '.blank'
+ })
```

### PostCSS Custom Media breaking changes

- `importFrom` and `exportTo` plugin options were removed
- implement logical evaluation of complex media queries

#### How to migrate

If you used the `importFrom` or `exportTo` plugin options you will need to refactor your code so that you no longer rely on those sub-features. 

We also recommend the usage of [PostCSS Global Data](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-global-data#readme) where `importFrom` was used. This plugin allows you to inject data from any source so the plugins have the data they need to generate media queries, custom properties, or custom selectors. It needs to run before PostCSS Preset Env for it to work.

If you use relatively complex media queries together with `@custom-media` you should verify that the outcome is still the same.

If you used custom media references without parenthesis you must add these :

```diff
@custom-media --foo (min-width: 320px);

- @media --foo {}
+ @media (--foo) {}
```

### PostCSS Custom Properties breaking changes

- `importFrom` and `exportTo` plugin options were removed

#### How to migrate

If you used the `importFrom` or `exportTo` plugin options you will need to refactor your code so that you no longer rely on those sub features. 

We also recommend the usage of [PostCSS Global Data](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-global-data#readme) where `importFrom` was used. This plugin allows you to inject data from any source so the plugins have the data they need to generate media queries, custom properties, or custom selectors. It needs to run before PostCSS Preset Env for it to work.

### PostCSS Custom Selectors breaking changes

- `importFrom` and `exportTo` plugin options were removed
- always use :is() in transformed selectors

The usage of `:is()` is important to align Custom Selectors with its draft specification and with CSS Nesting.

#### How to migrate

If you used the `importFrom` or `exportTo` plugin options you will need to refactor your code so that you no longer rely on those sub-features.

We also recommend the usage of [PostCSS Global Data](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-global-data#readme) where `importFrom` was used. This plugin allows you to inject data from any source so the plugins have the data they need to generate media queries, custom properties, or custom selectors. It needs to run before PostCSS Preset Env for it to work.

If you use pseudo-elements in custom selectors (e.g. `::before`) you will need to rewrite your custom selectors to remove these.

```diff
- @custom-selector :--pseudos ::before, ::after;
-
- :--pseudos {
+ ::before, ::after {
  content: "";
}
```

If you use complex selectors (e.g. `.foo + .bar`) you will need to verify your project.
The matched elements can be different.

### PostCSS Focus Visible breaking changes

We've changed generated classes so it prepends `.js-focus-visible` to them. That way CSS is applied when the polyfill is known to be running. This class is added automatically by [WICG's polyfill](https://github.com/WICG/focus-visible).

Even though there's no migration needed for this change, you might have been relying on the previous behavior which is why we've flagged this release as major.

### PostCSS Focus Within breaking changes

We've changed generated classes so it prepends `.js-focus-within` to them. That way CSS is applied when the polyfill is known to be running. This class is added automatically by our browser polyfill which is now bundled within `postcss-focus-visible` as opposed to using [the one from JSXTools](https://github.com/jsxtools/focus-within).

#### How to migrate

- Import the polyfill from the PostCSS Plugin:

```js
import focusWithinInit from 'postcss-focus-within/browser';

focusWithinInit();
```

### PostCSS Has Pseudo breaking changes

We have deprecated [the experimental version](https://www.npmjs.com/package/@csstools/css-has-pseudo-experimental) of the plugin. All issues have been resolved in the main plugin and the experimental plugin is no longer maintained.

#### How to migrate

- Re-build your CSS with the new version of the library.
- If you were relying on `@csstools/css-has-pseudo-experimental`, please use [css-has-pseudo](https://www.npmjs.com/package/css-has-pseudo).
- If you use a CDN URL, please update it.

```diff
- <script src="https://unpkg.com/css-has-pseudo/browser"></script>
+ <script src="https://unpkg.com/css-has-pseudo/dist/browser-global.js"></script>
```

```diff
- <script src="https://unpkg.com/css-has-pseudo/browser.min"></script>
+ <script src="https://unpkg.com/css-has-pseudo/dist/browser-global.js"></script>
```

### PostCSS Logical breaking changes

We have removed support for the `logical` keyword for  `margin`, `padding`, `border-width`, `border-style`, `border-color` properties. The main reason is that the rest of the spec has been implemented by all main browsers but none of them support the `logical` keyword. There's also a warning around it on the spec. See [4.7. Four-Directional Shorthand Properties](https://www.w3.org/TR/css-logical-1/#logical-shorthand-keyword) and also [[css-logical] Flow-relative syntax for margin-like shorthands #1282](https://github.com/w3c/csswg-drafts/issues/1282).

We have also removed support for transforming `resize`, `float`, and `clear`. The reason for this is that support on browsers differs greatly from the majority of the properties. This was a concern for us on PostCSS Preset Env given that we only run plugins that are needed depending on your browserconfig. As an example, this would mean that `logical` would be running and transforming `padding-block` when you wouldn't really need it.

We have removed support for the `preserve` attribute. Logical properties can map to different physical properties which could lead to unexpected results.

We have also changed how the plugin works in general. It no longer uses `:dir` to apply logical properties. This was done for several reasons:

- It increases the specificity of the generated CSS which is not ideal.
- It does not fully cover all use cases (e.g. for vertical languages).

#### How to migrate

- If you were relying on the usage of `:dir` you need to refactor your code.
- The `dir` option has been removed. If you were using it, you can now change the `inlineDirection` option:

```diff
postcssLogical({
-  dir: 'rtl',
+  inlineDirection: 'right-to-left',
});
```

- If you were relying on transforming `resize`, `float`, and `clear` you should now also include [postcss-logical-float-and-clear](https://www.npmjs.com/package/@csstools/postcss-logical-float-and-clear) and [postcss-logical-resize](https://www.npmjs.com/package/@csstools/postcss-logical-resize) in your build.


### PostCSS Nesting breaking changes

We have removed support for Deno. We never released updates for Deno and we feel we are not helping users by documenting this as supported. If we were to bring this back, it would be in a maintainable way that would support all of the plugins and not only Nested.

Deno is actively working on better support for JavaScript hosted on NPM so if you were relying on this feature, it might get possible to use this in Deno natively. See: https://deno.land/manual@v1.29.4/node/npm_specifiers

### Prefers Color Scheme breaking changes

The old CDN URLs have been removed.

`color-depth` fallback has been removed.

The `no-preference` support has been dropped as this has been removed from the spec.

The old global object has been removed.

#### How to migrate

- Re-build your CSS with the new version of the library.
- If you use a CDN URL, please update it.

```diff
- <script src="https://unpkg.com/css-prefers-color-scheme/browser"></script>
+ <script src="https://unpkg.com/css-prefers-color-scheme/dist/browser-global.js"></script>
```

```diff
- <script src="https://unpkg.com/css-prefers-color-scheme/browser.min"></script>
+ <script src="https://unpkg.com/css-prefers-color-scheme/dist/browser-global.js"></script>
```

- Use `prefersColorSchemeInit` to initialize the polyfill in the browser.

```diff
- initPrefersColorScheme()
+ prefersColorSchemeInit()
```

- Remove `@media (prefer-color-scheme: no-preference)` from your CSS.

`@media (prefers-color-scheme: no-preference)` was removed from the specification and should be equivalent to not having any media query.

```diff
- @media (prefers-color-scheme: no-preference) {
- 	.some-selector {
- 		/* your styles ... */
- 	}
- }
+ .some-selector {
+ 	/* your styles ... */
+ }
```

### `exportTo` removal

#### `postcss-custom-selectors`

The `exportTo` option **used** to specify destinations where custom selectors can be exported to, which might have been CSS, JS, and JSON files, functions, and directly passed objects.

This feature has been removed as it was outside the scope of the plugin.

```js
postcssCustomSelectors({
	exportTo: 'path/to/file.css' // @custom-selector :--heading h1, h2, h3;
});
```

The replacement for this feature is [PostCSS Extract](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-extract#readme).

To match the format from the removed `exportTo` option you can use this snippet :

```js
const postcss = require('postcss');
const postcssCustomSelectors = require('postcss-custom-selectors');
const postcssExtract = require('@csstools/postcss-extract');

postcss([
	postcssExtract({
		queries: {
			customSelectors: 'atrule[name="custom-selector"]'
		},
		results: (results) => {
			const formatted = {}

			results.customSelectors.forEach((atRule) => {
				const splitIndex = atRule.params.indexOf(' '); // split after the custom selector name
				formatted[atRule.params.slice(0, splitIndex)] = atRule.params.slice(splitIndex+1).trim();
			});

			console.log({
				customSelectors: formatted
			});
		}
	}),
	postcssCustomSelectors(/* pluginOptions */)
]).process(YOUR_CSS /*, processOptions */);
```
