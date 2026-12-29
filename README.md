# Compare Price Tables

<!-- auto-github -->

A WordPress plugin that renders a complete feature-comparison matrix with a computed annual-savings badge for each plan, built from one plain-text definition placed inside a shortcode.

- No admin screen, no builder: type the shortcode in the Shortcode block or the classic editor.
- Each plan header shows the monthly price, the yearly price and "Save N%".
- One plan can be highlighted with an accent and the text "Recommended".
- Semantic, keyboard- and screen-reader-readable table; works without JavaScript; scrolls horizontally on narrow screens.
- Runs entirely on your own site: no remote calls, no telemetry, no account, no stored options or user data.

## Usage

```
[compare_price_table highlight="Pro" currency="EUR"]
plan: Name | monthly | yearly
row: Label | value | value ...
[/compare_price_table]
```

- `plan:` one line per plan. Prices are decimals with at most two places. `yearly` may be empty.
- `row:` one line per feature, exactly one value per plan, in plan order. `yes` and `no` render as "Yes" and "No".
- `highlight` (optional) names one plan. `currency` (optional, default `EUR`) is three upper-case letters.
- Limits: 1 to 6 plans, 1 to 30 rows, names and labels up to 40 characters, values up to 80 characters.
- Blank lines are ignored.
- Save N% is `round((1 - yearly / (monthly × 12)) × 100)`, and 0 when the yearly price is not lower.

## Example

The content you place in a page:

```
[compare_price_table highlight="Pro"]
plan: Basic | 9.00 | 90.00
plan: Pro | 19.00 | 190.00
row: Projects | 3 | Unlimited
row: Support | no | yes
[/compare_price_table]
```

```html
<div class="cpt-wrap" tabindex="0" role="region" aria-label="Plan comparison, scrolls horizontally"><table class="cpt-table"><caption>Plan comparison</caption><thead><tr><td class="cpt-corner"></td><th scope="col" class="cpt-plan"><span class="cpt-name">Basic</span><span class="cpt-monthly">9.00 EUR / month</span><span class="cpt-yearly">90.00 EUR / year</span><span class="cpt-save">Save 17%</span></th><th scope="col" class="cpt-plan cpt-highlight"><span class="cpt-badge">Recommended</span><span class="cpt-name">Pro</span><span class="cpt-monthly">19.00 EUR / month</span><span class="cpt-yearly">190.00 EUR / year</span><span class="cpt-save">Save 17%</span></th></tr></thead><tbody><tr><th scope="row">Projects</th><td>3</td><td class="cpt-highlight">Unlimited</td></tr><tr><th scope="row">Support</th><td>No</td><td class="cpt-highlight">Yes</td></tr></tbody></table></div>
```

A malformed definition shows a notice only to users who can edit posts; other visitors see nothing:

```
[compare_price_table]
plan: Free | 0 |
plan: Basic | 9 | 90
plan: Pro | 19 | 190
row: Support | no | yes
[/compare_price_table]
```

```
Compare Price Tables: row "Support" needs 3 values.
```

## Styling

The stylesheet `assets/style.css` loads only on pages that contain the shortcode. It inherits the theme font and text colour. Adjust the accent and border colours in your theme's CSS:

```css
.cpt-wrap { --cpt-accent: #0a5c36; --cpt-border: #b8c0c8; }
```

## Installation

1. Upload the plugin folder `compare-price-tables` to `wp-content/plugins/`, or use Plugins > Add New > Upload Plugin with the ZIP.
2. Activate the plugin under Plugins.
3. Add the shortcode with a definition to a page or post.

Requires WordPress 6.0 or later and PHP 7.4 or later.

## Update

1. Deactivate the plugin under Plugins.
2. Replace the folder `wp-content/plugins/compare-price-tables` with the new version, or upload the new ZIP under Plugins > Add New > Upload Plugin and confirm replacing the current version.
3. Activate the plugin again. Your shortcodes stay unchanged; there are no settings to migrate.

## Uninstall

1. Deactivate and delete the plugin under Plugins.
2. Shortcodes already placed in content stay there as plain text; remove them by hand.
3. The plugin creates no database tables, options or files outside its folder, so nothing else needs deleting.

## Privacy

- No remote calls, no telemetry, no external fonts, scripts or images.
- No options, post meta or user data are stored.
- Definitions live only in your own post content.

## Licence

GPL-2.0-or-later. See `LICENSE.txt`. This plugin is not affiliated with or endorsed by WordPress or the WordPress Foundation.

## Get it

One-time purchase, current price and download on the product page: https://faber-digital.de/p/01MB1BEAYR5KNB28HKQ1FA4DHD

Runs only on your own system. Nothing is sent to the seller. Published by STAVRON (faber-digital.de).
