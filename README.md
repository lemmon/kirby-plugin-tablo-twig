# Tablo Twig Template

Internal Kirby plugin for [Tablo Themes](https://tablo.supply/) that swaps Kirby's template component to render Twig files alongside PHP. It implements Twig support exactly the way Tablo themes expect, borrowing ideas from the now-abandoned Twig integration by amteich and its maintained fork by wearejust, while remaining a Tablo-specific solution rather than a competitor. If you need a plug-and-play Twig plugin for general Kirby projects, use the Twig Templates plugin from wearejust instead: https://plugins.getkirby.com/wearejust/twig.

## Install Notes

```sh
# 1. Add the plugin as a submodule
git submodule add https://github.com/lemmon/kirby-plugin-tablo-twig site/plugins/tablo-twig

# 2. Install Twig runtime for template rendering
composer require twig/twig

# 3. Optional: install Kirby CLI helpers
composer require getkirby/cli
```

## Optional: Twig JSX component syntax

The plugin can register [twig-jsx](https://github.com/lemmon/twig-jsx) so templates may use JSX-like tags (for example `<Button />`) that compile to `{% include %}` / `{% embed %}`. Install it in the project root:

```sh
composer require lemmon/twig-jsx
```

Then enable it in site config:

```php
return [
    'tablo.twig.jsx.enabled' => true,
];
```

Place component templates under `site/snippets/components/` (for example `Button.twig`). Call-site expressions use JSX-style braces, for example `<Button href={page.url} />`; inside components, every prop arrives in the `props` bag. Spread remaining HTML attributes with `{{ props|spread }}` (or `{{ props.except('class')|spread }}`). Quoted prop values are static strings; dynamic values use the expression form (`href={url}`), not interpolation inside quotes.

## PHP helper: `twig()`

The plugin declares a global `twig()` PHP function for rendering Twig — including JSX component syntax — from PHP snippets:

```php
echo twig('<Button variant="primary" href={url}>{{ label }}</Button>', [
    'url'   => $url,
    'label' => 'Subscribe',
]);
```

String props are quoted (`variant="primary"`); variable props use brace expressions (`href={page.url}`).

## Debug Toolbar

The plugin no longer ships a debug toolbar. Use [dev-toolbar](https://github.com/lemmon/dev-toolbar) instead: the current breakpoint, the viewport size, and click-to-measure rulers. Load it in the base template in debug mode only:

```twig
{% if option('debug') %}
<script type="module" src="https://cdn.jsdelivr.net/gh/lemmon/dev-toolbar@1/dev-toolbar.js"></script>
{% endif %}
```

Shift+G shows or hides it, Shift+M turns measuring on.
