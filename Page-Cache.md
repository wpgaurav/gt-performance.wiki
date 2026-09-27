# Page Cache

GT Performance stores a rendered page as a file and serves it back from `advanced-cache.php`, before WordPress boots. A hit costs one config read and decrypt, one hash, and two file reads.

Settings live on the **Page Cache** tab.

![Page Cache tab: origin cache toggles and one-click lifetime presets](https://raw.githubusercontent.com/wiki/wpgaurav/gt-performance/images/page-cache-settings.png)

## The request path

```
wp-settings.php
  └─ wp-content/advanced-cache.php     ← the drop-in
       ├─ read and decrypt wp-content/cache/gt-performance/config.json
       ├─ load six runtime classes from the plugin directory
       ├─ build a RequestContext from $_SERVER / $_COOKIE
       ├─ Eligibility::decide()         ← may bypass here
       ├─ CacheKey::hash()
       └─ serve pages/<xx>/<hash>.html  → exit
  └─ (miss) WordPress loads normally
       └─ PageCacheModule validates the response, runs the optimizers, stores it
```

Nothing in the hit path touches the database or the plugin autoloader. If the config file is missing, cannot be decrypted, or names a plugin directory that no longer exists, the drop-in returns and WordPress renders the page normally. See [Architecture](Architecture) for the drop-in contract and the encrypted config format.

## When pages are stored

Capture only runs when both of these are true:

- `wp-content/advanced-cache.php` is the GT Performance drop-in (status `owned`)
- `WP_CACHE` is `true`

Until then nothing reads what capture would write, so the plugin skips the work. Install the drop-in from **Dashboard > Operations > Install page-cache drop-in**, or:

```bash
wp gt-performance cache install-dropin
```

The installer refuses to overwrite an `advanced-cache.php` owned by another plugin. When `WP_CACHE` is not already true it writes `define( 'WP_CACHE', true ); // Added by GT Performance` into `wp-config.php`, and it stops with an error instead of editing a custom `WP_CACHE` declaration it does not recognize. See [Installation](Installation).

Admin, AJAX and cron requests, feeds and `robots.txt` are never captured.

## Whether a request is eligible

Checked in this order by [`Eligibility`](https://github.com/wpgaurav/gt-performance/blob/main/src/Cache/Eligibility.php). The first failure wins and becomes the bypass reason:

| Reason | Bypasses when |
|---|---|
| `javascript_asset` | The request carries `gtperf_js` (a minified script delivery, never an HTML page) |
| `cache_disabled` | **Enable origin page cache** is off |
| `method` | Not `GET` or `HEAD` |
| `host_missing` | No `Host` header |
| `foreign_host` | The host is not one this site answers to |
| `authorization` | An `Authorization` header is present |
| `path:…` | The path matches a bypass path, on segment boundaries |
| `query:…` | A query parameter is on the bypass list |
| `unknown_query:…` | **Any** query parameter that is not on the ignored list |
| `cookie:…` | A cookie name starts with a bypass prefix |

The allowed hosts are the hosts of `home_url()` and `site_url()`. Add aliases, such as a second mapped domain, with the `gt_performance_canonical_hosts` filter, then save settings once so the drop-in's compiled config picks them up. Refusing unknown hosts keeps a catch-all virtual host from minting cache entries (and preload URLs) for hostnames nobody on the site chose.

The `unknown_query` rule surprises people: an unrecognized query parameter bypasses the cache rather than creating a new cache entry. This is deliberate. An attacker cannot fill your disk by requesting `?a=1`, `?a=2`, `?a=3`, and a parameter your site actually uses can never be silently ignored into a wrong hit. Add parameters you want *ignored* (stripped from the key, still cached) to **Parameters that do not change content**. See [Cache Exclusions](Cache-Exclusions).

Defaults:

- **Ignored** (cached, parameter dropped from the key): `fbclid`, `gclid`, `gbraid`, `msclkid`, `utm_campaign`, `utm_content`, `utm_medium`, `utm_source`, `utm_term`
- **Bypassed**: `add-to-cart`, `customize_changeset_uuid`, `elementor-preview`, `fluent-cart`, `preview`, `s`, `wc-ajax`, `gtperf_verify`, `gtperf_safe_mode`, `gtperf_css_preview`, `gtperf_css_build`, `gtperf_js`
- **Bypass paths**: `/wp-admin/`, `/wp-login.php`, `/wp-cron.php`, `/wp-json/`, `/xmlrpc.php`
- **Bypass cookies**: `comment_author_`, `wordpress_logged_in_`, `wordpress_no_cache`, `wp-postpass_`

Commerce adapters add their own paths, cookies and parameters on top, and Jetpack compatibility adds Jetpack's visitor-state cookies. See [Commerce Safety](Commerce-Safety).

## The cache key

```
scheme | host | path | sorted-query | variant | generation
```

hashed with SHA-256. The host is lowercased, ignored parameters are removed, and the remaining query is sorted by name. `variant` is `public`, or `mobile` when **Separate cache for mobile HTML** is on and the user agent matches `Mobile|Android|iPhone|iPad` (case-insensitive). `generation` is a counter in the settings that increases on every settings save, so one save makes every stored entry unreachable without touching the files. Saving settings in the admin also purges the page cache outright, and [garbage collection](#storage-limits-and-cleanup) removes anything left from older generations.

The drop-in and WordPress build this key through the same code, and a test asserts they agree byte for byte. If they ever diverge, every page misses forever, or worse, the drop-in reaches a different bypass decision than WordPress and serves a cached page to a signed-in visitor.

Leave the mobile variant off for a normal responsive theme. It doubles what has to be stored, warmed and purged, and it adds `User-Agent` to `Vary`.

## What is never stored

Even on an eligible request, the rendered response is validated before it is written:

| Reason | Condition |
|---|---|
| `status:NNN` | Anything other than HTTP 200 |
| `not_html` | Empty body, or no `<!doctype html>` / `<html>` tag |
| `set_cookie` | The response sets **any** cookie |
| `private_cache_control` | `Cache-Control` contains `no-store` or `private` |
| `content_type` | `Content-Type` is not `text/html` |
| `donotcachepage` | `DONOTCACHEPAGE` is defined and truthy |

The `set_cookie` rule is what stops a personalized response leaking. If a plugin starts a session or sets a preference cookie while rendering, that page is not stored, with no configuration required. A response that fails validation is sent with `Cache-Control: no-store, private, max-age=0` plus `CDN-Cache-Control: no-store` and `Cloudflare-CDN-Cache-Control: no-store`, so no shared cache in front of the origin keeps it either.

## Freshness

Four windows, all configurable under **Cache lifetime**:

| Setting | Label | Default | Meaning |
|---|---|---|---|
| `fresh_ttl` | Fresh cache lifetime | 3600s | Served as `HIT` |
| `stale_ttl` | Stale cache retention | 86400s | Past fresh, still served instantly as `STALE` until a background rebuild replaces it |
| `stale_if_error` | Stale-on-error window | 86400s | Emitted as `stale-if-error` for shared caches. `0` turns it off |
| `browser_ttl` | Browser cache lifetime | 300s | `max-age` sent to the visitor's browser |

**One-click presets** fill the four fields; review them, then save:

| Preset | Fresh | Stale retention | Stale-on-error | Browser |
|---|---|---|---|---|
| Maximum impact | 1h | 24h | 24h | 5m |
| Balanced | 30m | 12h | 24h | 5m |
| Frequently updated | 5m | 1h | 6h | 5m |

A stale entry is served instantly and never makes a visitor wait. Once a minute the queue runner looks for stale entries and queues preloads for a few of them (5 per sweep by default, adjustable with the `gt_performance_revalidate_batch` filter, capped at 200). The sweep only runs while **Warm cache after a full purge** is on, and it tops up only after the previous batch has been worked off. A request carrying `X-GT-Preload` skips a stale copy and falls through to WordPress (reported as `REVALIDATE`), which is how a preload actually refreshes content instead of reading its own stale output. Fresh entries are still served to preload requests, so a burst of preloads cannot stampede the origin.

Past `fresh_ttl + stale_ttl` an entry is expired and the next request renders it again.

## Response headers

| Header | Values |
|---|---|
| `X-GT-Cache` | `HIT`, `STALE`, `MISS`, `REVALIDATE`, `EXPIRED`, `SAFE-MODE`, and with debugging on, `BYPASS` and `DYNAMIC` |
| `X-GT-Cache-Reason` | The bypass or not-stored reason, **only when Diagnostic logging is on**. On theme-rendered pages punctuation is stripped (`path:/cart/` arrives as `pathcart`) |
| `X-GT-Cache-Key` | First 12 characters of the key hash, **only when Diagnostic logging is on** |
| `ETag` | SHA-256 of the stored body. A matching `If-None-Match` gets a 304 |
| `Age` | Seconds since the entry was stored |
| `Cache-Control` | `public, max-age=<browser>, s-maxage=<fresh>, stale-while-revalidate=<stale>`, plus `stale-if-error` when it is above 0 |
| `Vary` | `Accept-Encoding`, plus `User-Agent` when the mobile variant is on |

`MISS` means no usable entry was on disk and WordPress rendered the page. It is stored if it passes validation. `EXPIRED` comes from the drop-in when an entry is past its stale window. WordPress usually replaces it with `MISS` when it stores the new copy. `REVALIDATE` marks a preload that deliberately skipped a stale copy.

`BYPASS` (the request was not eligible), `DYNAMIC` (the response failed validation), `X-GT-Cache-Reason` and `X-GT-Cache-Key` are sent only while **Diagnostic logging** (the `debug` setting, on the Optimization tab under **Diagnostics**) is on, so a production site does not advertise its bypass rules or key collisions. If you see no `X-GT-Cache` header at all, the request was bypassed with debugging off, or the drop-in is not installed.

## Safe mode

Safe mode stops every HTML transformation and stores nothing, without changing a setting or touching the drop-in:

```php
define( 'GTPERF_SAFE_MODE', true ); // wp-config.php
```

With the page cache active, safe-mode responses carry `X-GT-Cache: SAFE-MODE` and `no-store`. The constant is checked once WordPress loads, not by the drop-in, so pages already on disk keep being served until they are purged. Purge the cache after defining it. See [Troubleshooting](Troubleshooting).

## Storage limits and cleanup

A garbage collector runs hourly and examines up to 4,000 cache entries per pass. It removes:

- entries stored under an older settings generation (unreachable after a save)
- entries past their stale window
- temporary files a crashed write left behind for more than an hour
- metadata that can no longer be parsed
- generated CSS and font files nothing has requested for 14 days

Then it enforces the **cache size budget**, `cache.entry_budget`: 5,000 entries by default, oldest evicted first, `0` for no limit, at most 200,000. Shared hosts often bill by file count, and every cached variant is two files. There is no admin field for the budget. Change it through a settings export and import (see [Tools](Tools)):

```bash
wp gt-performance config export --file=settings.json
# edit settings.cache.entry_budget
wp gt-performance config import settings.json
```

[Cache warming](Cache-Warming) stops at the same budget.

## Storage layout

```
wp-content/cache/gt-performance/
├── config.json              ← encrypted runtime cache config (see Architecture)
├── redis-config.json        ← encrypted Redis runtime config
├── .htaccess                ← denies *.json on Apache
├── pages/<xx>/<hash>.html   ← cached body
├── pages/<xx>/<hash>.meta.json
├── assets/css/              ← generated unused-CSS files (publicly reachable by design)
├── assets/fonts/            ← self-hosted Google Fonts (publicly reachable by design)
└── locks/
```

`pages/` and `locks/` get an empty `index.html` and a deny-all `.htaccess`. Both config files are written with `0600` permissions. `assets/` stays reachable because the browser fetches generated CSS and fonts from it. Minified JavaScript is not written here: it is kept in WordPress transients and delivered through a signed URL (see [JavaScript Optimization](JavaScript-Optimization)).

Metadata is plain JSON holding timestamps, the URL and the generation. Entries are written to a temporary sibling and renamed into place, so a request can never read a half-written page. A full purge re-creates the directory guards it walks past.

## Clearing the cache

Publishing, updating, unpublishing and commenting purge the affected pages automatically, and a full purge starts a warm run. What each change purges, the purge preview, manual purges and verified receipts are on [Purging](Purging).

## Related

[Purging](Purging) · [Cache Warming](Cache-Warming) · [Cache Exclusions](Cache-Exclusions) · [Commerce Safety](Commerce-Safety) · [Architecture](Architecture) · [Diagnostics](Diagnostics)
