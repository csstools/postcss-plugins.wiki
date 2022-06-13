We're very mindful of the impact that major releases have which is why we're trying to keep the changes well documented, well thought out and establish a good way to move forward.

The following plugins have been impacted: 


### PostCSS Preset Env breaking changes

`enableClientSidePolyfill` now defaults to `false` as opposed to `true`. This disables by default the following plugins:


These plugins require browser polyfills and transform your CSS in ways that makes you dependent on the browser polyfill.
As these plugins are rarely used and can be harmful we prefer to have these disabled by default.


If you did rely on these transformations you should now pass the option as `true` as opposed as not needing to pass it:

```diff
postcssPresetEnv({
+  enableClientSidePolyfill: true
});
```