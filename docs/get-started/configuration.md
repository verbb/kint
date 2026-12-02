# Configuration

You can customise Kint’s settings using a PHP configuration file. This is optional: each setting has a default, so you only need to include the values you want to change.

To override a setting, create `kint.php` in your Craft project’s `/config` directory and return an array of setting names and values. For example, the following will limit debugging output to four levels of nested values:

```php
<?php

return [
    'kintSettings' => ['depth_limit' => 4],
];
```

All other settings keep their defaults. Add any further settings you want to change to the same array. The options below explain the available settings and their defaults. You can also manage many of these settings in the control panel under **Settings → Kint**.

## Configuration Options

::: reference
### `kintSettings`

**Type:** `array` · **Default:** `[]`

The [Kint Settings](https://kint-php.github.io/kint/settings/) to apply globally. For example, `['enabled_mode' => false]` turns off the `microtime()` and `trace()` Twig functions and Kint's PHP `d()` and `s()` helpers. The Twig `d()`, `s()` and `j()` functions follow Craft's `devMode` instead.
:::


::: reference
### `richRendererSettings`

**Type:** `array` · **Default:** `[]`

The [Rich Renderer Settings](https://kint-php.github.io/kint/settings/).
:::
