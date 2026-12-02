# Overview
Kint is an interactive debugger for PHP applications. Full documentation is available at https://github.com/kint-php/kint/.

Kint's output is interactive, with keyboard shortcuts to expand and collapse objects, and it separates an object's content from its methods.

The Twig `d()`, `s()` and `j()` functions only output anything while Craft's `devMode` is enabled. The `microtime()` and `trace()` Twig functions, and Kint's own `d()` and `s()` helpers in PHP, aren't tied to `devMode`. To turn those off on an environment, set Kint's `enabled_mode` to `false` with the `kintSettings` setting described on [Configuration](docs:get-started/configuration).

![An expanded value in the Kint debugger](../../screenshots/kint-debugger.png)

## Using Kint
- Click anywhere on the bar to unfold it
- Double click + to unfold all children
- Press d to toggle keyboard navigation.
- Press the “⇄” icon on the right to see what code you’d need to use to get at a piece of data.
- Press the “⌕” icon on the right to open a live search.
- Change tabs to see different views of data.
- You can sort tables of data by clicking on the headers.
