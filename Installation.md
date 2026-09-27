# Installation

## Requirements

| | |
|---|---|
| WordPress | 6.6 or newer, single site (activation stops on multisite) |
| PHP | 8.1 or newer |
| Extensions | `dom`, `json`, `openssl` |
| `wp-config.php` | A real `AUTH_KEY` (16+ characters, not the sample placeholder). The runtime configuration the drop-ins read is encrypted with a key derived from it. |
| Database | MySQL or MariaDB, or SQLite on WordPress Studio and Playground |
| Writable | `wp-content/cache/`, and `wp-content/` for drop-ins |
| Optional | A Redis server and the PhpRedis extension for the object cache |

Works on shared hosting. Nothing requires root, a worker, or a paid tier of anything.

## Install

1. In wp-admin, go to **Plugins > Add New Plugin**, search for **GT Performance**, then click **Install Now** and **Activate**. To install by hand, download [gt-performance.zip](https://downloads.wordpress.org/plugin/gt-performance.zip) and upload it under **Plugins > Add New Plugin > Upload Plugin**.
2. Open **GT Performance** in the admin menu.
3. On the **Dashboard**, click **Install page-cache drop-in**.
4. Enable only the modules you have tested against your theme.

Step 3 copies `advanced-cache.php` into `wp-content/` and enables `WP_CACHE` in `wp-config.php`. Until it runs, origin caching is configured but inactive.

If `wp-config.php` already declares `WP_CACHE` in a way the plugin can't safely edit, or isn't writable, add the line yourself just after the opening `<?php`:

```php
define( 'WP_CACHE', true );
```

Updates come from WordPress.org like any other directory plugin.

## Verify it works

```bash
curl -sSI https://example.com/ | grep -i x-gt-cache   # MISS
curl -sSI https://example.com/ | grep -i x-gt-cache   # HIT
```

Test logged out. `wordpress_logged_in_` is a bypass cookie, so a signed-in request will never hit. A bypassed request sends `X-GT-Cache: BYPASS` with an `X-GT-Cache-Reason` only while **Diagnostic logging** is on; see [Diagnostics](Diagnostics).

```bash
wp gt-performance doctor
```

should report the page-cache drop-in `owned` and `WP_CACHE` `enabled`.

## A sane rollout order

Each step is independently reversible. Do them one at a time and check the site in between. Front-end optimizations only run on responses the page cache stores, so they need step 1 in place, and signed-in visitors always see the unoptimized page.

1. **Page cache only.** Live with it for a day. Turn on [Cache Warming](Cache-Warming) once hits look right.
2. **Media**: lazy loading and dimensions. Low risk, real Core Web Vitals gain.
3. **Fonts**: self-host Google Fonts. Removes third-party requests.
4. **Unused CSS** at a 10% rollout, then raise it. See [CSS Optimization](CSS-Optimization).
5. **JavaScript** minify, then defer, then (only if you need it) delay.
6. **Cloudflare** or a **CDN**, once the origin behaves.
7. **Redis object cache**, if you have Redis.

Skipping to step 5 on a live store is how people conclude caching plugins are dangerous.

## Deactivating and uninstalling

Deactivating turns the origin page cache off, removes the page-cache and object-cache drop-ins if GT Performance owns them, puts `WP_CACHE` back the way it found it, and unschedules its background events. After reactivating, turn **Enable origin page cache** back on under **Page Cache** and reinstall the drop-in from the Dashboard.

Deleting the plugin keeps your settings and data unless **Remove all data when the plugin is deleted** is enabled (**Optimization** tab, **Diagnostics** panel). With it on, uninstall removes the plugin's options, its `gtperf_*` database tables, and the whole `wp-content/cache/gt-performance/` directory, including the Redis configuration file, which holds credentials.

## Related

[Page Cache](Page-Cache) · [Diagnostics](Diagnostics) · [Upgrading](Upgrading)
