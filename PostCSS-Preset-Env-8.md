We're very mindful of the impact that major releases have which is why we're trying to keep the changes well documented, well thought out and establish a good way to move forward.

The following plugins have been impacted: 


### PostCSS Preset Env breaking changes

`enableClientSidePolyfill` now defaults to `false` as opposed to `true`. This disables by default the following plugins:


These plugins require browser polyfills that are rarely bundled. This should _slightly_ reduce the amount of work that is done by PostCSS as those plugins won't run by default.

If you did rely on these transformations you should now pass the option as `true` as opposed as not needing to pass it:

```diff
postcssPresetEnv({
+  enableClientSidePolyfill: true
});
```