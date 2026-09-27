# Cloudflare

Manages exactly one Cloudflare **Cache Rule** and purges exact URLs. Everything works on the **Free** plan: no Workers, no APO, no Argo, no paid plan.

Off by default. Configure it on the **Cloudflare** tab.

## Credentials

Two authentication modes, chosen with the **Authentication** setting:

| Mode | What you enter | Notes |
|---|---|---|
| Scoped API token (recommended) | **Scoped API token** | Needs exactly three permissions on this site's zone (below). |
| Global API Key (legacy) | **Global API Key** and **Cloudflare account email** | Account-wide. Use it only to create a scoped token, then clear it. |

The token needs these permissions, in the wording Cloudflare's dashboard uses:

- `Zone → Zone → Read`
- `Zone → Cache Purge → Purge`
- `Zone → Cache Rules → Edit` (permission group "Cache Settings Write")

Saved secrets are encrypted at rest in the options table, and a blank field on save keeps the secret already stored. The same values can come from `wp-config.php` instead, which takes precedence over saved settings:

```php
// Scoped token mode.
define( 'GTPERF_CLOUDFLARE_API_TOKEN', '…' );

// Or Global API Key mode (both constants required).
define( 'GTPERF_CLOUDFLARE_GLOBAL_API_KEY', '…' );
define( 'GTPERF_CLOUDFLARE_EMAIL', 'you@example.com' );

// Optional: the domain used for zone discovery.
define( 'GTPERF_CLOUDFLARE_DOMAIN', 'example.com' );
```

A defined token constant forces token mode. The two Global API Key constants force Global API Key mode when no token constant exists. See [Constants Reference](Constants-Reference).

### Getting a token

The **Get an API token** panel offers two routes:

- **Create token at Cloudflare** opens Cloudflare's Create Token form in your browser with the token name (`GT Performance - <domain>`) and zone filled in. Cloudflare does not preselect the permission groups, so pick the three above, then paste the token into **Scoped API token** and save.
- **Create scoped token** appears when a Global API Key and account email are on file. GT Performance mints a token limited to this site's zone with exactly those three permissions, tests it (token verification plus a cache-ruleset read) before saving it, and switches the connection to token mode. Clear the Global API Key afterwards.

Cloudflare offers no sign-in flow a plugin could use, so there is no "Connect with Cloudflare" button.

## Connect and synchronize

1. Save your credentials. Optionally set **Domain** (used for zone discovery) or **Zone ID** (skips discovery).
2. Click **Connect/sync Cloudflare** (on the Cloudflare tab or the Dashboard).

Sync discovers the zone when **Zone ID** is blank (it looks up the domain's last two labels first, then longer names, and matches only active zones), saves the Zone ID, creates or updates the managed rule, and turns the integration on. Before it writes, it stores a copy of the zone's current cache ruleset in the `gt_performance_cloudflare_backup` option. When the zone has no cache ruleset yet, sync creates one named "GT Performance cache rules".

Every other rule in the zone is left alone.

## The managed rule

GT Performance compiles your bypass policy (paths, cookie prefixes, and query parameters from the [Exceptions](Cache-Exclusions) tab, plus everything the active [commerce adapters](Commerce-Safety) and integrations add) into one rule with the ref `gt-performance-free-html-cache`. With default settings on `example.com`, the expression begins:

```
(http.host eq "example.com")
and (http.request.method in {"GET" "HEAD" "PURGE"})
and (not (http.request.uri.path eq "/wp-admin" or starts_with(http.request.uri.path, "/wp-admin/")))
…
and (not http.cookie contains "wordpress_logged_in_")
…
and (not (starts_with(http.request.uri.query, "s=") or http.request.uri.query contains "&s="))
…
```

What each part does:

- **Host.** The rule applies only to this site's hostname.
- **Methods.** `GET` and `HEAD`, plus `PURGE`, because Cloudflare evaluates cache rules for its internal single-file purge requests. Without it, exact-URL purges do not clear the edge copy.
- **Paths** match on segment boundaries, so `/checkout/` protects `/checkout` and everything below it without matching `/checkout-summary`.
- **Cookies** exclude any request whose cookie header contains a bypass prefix.
- **Query parameters** are anchored to a parameter boundary, so bypassing `s` does not also exclude `?utms=`. The expression avoids `concat()`, which Cloudflare allows only once per expression.

The rule's action:

| Setting | Value |
|---|---|
| Cache eligibility | Eligible for cache |
| Edge TTL | Respect origin (default), or override origin when **Cloudflare edge cache lifetime** is positive |
| Browser TTL | Respect origin |
| Serve stale while updating | On |
| Cache deception armor | On |
| Ignore query string order | On |
| Cache by device type | Follows **Separate cache for mobile HTML** on the Page Cache tab |
| Custom cache key | Excludes your ignored tracking parameters, only where the plan accepts it |

A custom cache key is an Enterprise capability. Sync always tries it first. When the plan rejects it, sync retries without it and remembers that, so drift checks compare against the rule your plan can actually store. The plan preview then reads "Not supported on this plan, so query-string exclusions are skipped".

The expression is never truncated. If Cloudflare rejects it, the sync fails and the notice shows Cloudflare's reason.

### Edge cache lifetime

**Cloudflare edge cache lifetime** (`cloudflare.edge_ttl`) defaults to `0`, which respects the origin. The origin sends `Cache-Control: public, max-age=<browser TTL>, s-maxage=<fresh time left>, stale-while-revalidate=<stale TTL>` on cacheable pages and `no-store` (plus `CDN-Cache-Control` and `Cloudflare-CDN-Cache-Control: no-store`) on everything it bypasses, so Cloudflare stores only what the origin would.

A positive value (up to 31536000 seconds) switches the rule to override origin freshness. Once the edge ignores the origin's `no-store`, any unrecognized query parameter could mint a private edge entry, so the rule is narrowed to requests with **no query string at all** (`http.request.uri.query eq ""`) and the query-parameter terms drop out. Keep `0` unless you have a specific reason.

**Explain this page** reports whether the managed rule matches a URL and flags the one unsafe combination: an overriding lifetime on a request the origin refuses to cache. See [Diagnostics](Diagnostics).

### Rule budget and overlaps

The plugin budgets for Cloudflare Free's 10 cache rules. Sync updates the existing managed rule in place, and refuses to create a new one when the zone already holds 10 rules.

It also reads every other enabled cache rule in the same phase that names this hostname or never tests `http.host` at all (so it applies to every hostname in the zone). These are listed as potential overlaps, marked when they match every hostname or bypass cache. GT Performance reports them and never edits them.

### Preview before you sync

**Preview live plan** (in the **Cloudflare Free rule compiler** panel) reads the zone without changing it and shows:

- **Planned operation**: create, update, or none
- **Free rule budget**: rules used out of 10
- **Managed-rule drift**: in sync, or needs reconciliation
- **Potential overlaps**, with each rule's description and expression
- **Custom cache key**: applied, or not supported on this plan
- **Compiled expression**: the exact text sync will send

`wp gt-performance cloudflare plan` prints the same plan as JSON.

### Keeping the rule current

Saving settings changes the origin policy immediately but never rewrites the Cloudflare rule on its own. Run **Connect/sync Cloudflare** again after you change bypass paths, cookies, or query parameters, after a commerce plugin is activated or removed, and after upgrading if the preview shows drift. While Cloudflare is enabled, a settings import, restore, or applied AI proposal that touches `cache.*` or `cloudflare.*` shows a reminder to sync.

## Purging

### Automatic purges

When the origin purges URLs (post saves, comments, term changes, commerce stock and price updates), the same URLs are queued for Cloudflare, de-duplicated, and sent once at the end of the request. A full origin purge sends a single purge-everything request instead.

Purge-everything clears the **entire zone**, including other hostnames in it. Full origin purges happen when you use **Purge GT cache**, when you publish with **Cache clearing after publishing** set to **Entire page and edge cache**, when you switch themes or save the Customizer or a menu, and whenever settings are saved in wp-admin (every save starts a new cache generation). See [Purging](Purging).

REST API edits authenticated with an Application Password, which carry no login cookie, purge the edge as well as the origin.

### How purge requests are sent

- **Batches of 100.** Exact URLs are sent to Cloudflare's purge endpoint 100 entries per request.
- **Device variants.** With **Separate cache for mobile HTML** on, each URL is purged as the plain URL plus three entries carrying `CF-Device-Type: desktop`, `mobile`, and `tablet`, matching the rule's cache-by-device-type key.
- **Retries.** A transport failure, HTTP 429, or HTTP 5xx is retried up to three times through WP-Cron. Each retry waits the longer of 60 seconds doubled per attempt and Cloudflare's `Retry-After` (capped at one day). Only the batches Cloudflare did not process are retried, with their device headers intact, and a retry never runs against a zone other than the one it was queued for. Other errors (a missing permission, for example) are not retried.
- **Full purge wins.** A successful purge-everything cancels every queued URL purge and scheduled retry.

The **Latest Cloudflare purge** panel on the Cloudflare tab shows the most recent result: **Accepted by Cloudflare**, **Failed; retry scheduled**, or **Failed; action needed**, with the time and Cloudflare's message. "Accepted" means Cloudflare took the request. It does not prove what visitors now receive.

### Interactive purges wait

**Purge GT cache**, the admin-bar purge actions, `wp gt-performance cache purge`, and AI operations send their Cloudflare purge immediately and wait for the answer. If Cloudflare fails, the notice says the local cache was cleared but Cloudflare did not finish.

### Verify a purge

**Purge and verify this URL** (admin bar) and `wp gt-performance cache verify --page-url=<url>` purge one URL, wait for Cloudflare, fetch the public page twice, and record a receipt. A receipt is **verified** only when the origin entry was removed, both fetches returned the same 200 response that was not private, and (with Cloudflare enabled) the first fetch was not an old Cloudflare `HIT` or `STALE` with a positive `Age`. Receipts appear under **Tools → Verified purge receipts**. See [Purging](Purging).

### WP-CLI

```bash
wp gt-performance cloudflare status
wp gt-performance cloudflare plan
wp gt-performance cloudflare sync
wp gt-performance cloudflare purge --page-url=https://example.com/some-post/
wp gt-performance cloudflare purge            # purges the entire zone
```

`cloudflare purge` talks to Cloudflare directly and touches only the edge. `wp gt-performance cache purge` clears the origin first and then the edge. See [WP-CLI](WP-CLI).

## Connection check

**Run connection check** walks each stage in order and stops at the first failure:

| Stage | What it checks |
|---|---|
| Integration enabled | Warns when the integration is switched off |
| Edge ownership | Fails when xCloud owns the edge (see below) |
| Credentials | The token, or the Global API Key and email, are readable |
| Authentication | Cloudflare accepts them; a token must report `active` |
| Zone lookup | The saved Zone ID can be read, or the domain resolves to an active zone; reports the zone and plan name |
| Cache rules read | The zone's cache ruleset can be read (a zone with no ruleset yet passes) |
| Cache rules write | Rewrites the managed rule with its own current contents, which changes nothing but proves the write permission. Skipped until the rule exists. |

This matters because reading rules and writing them are different permissions, and Cloudflare returns a similar rejection for several missing ones. Failures show Cloudflare's own error text and code, the endpoint that failed (with zone and ruleset IDs masked), and a permission hint on HTTP 400, 401, and 403. A transport failure is reported as a network or firewall problem, not a credential problem. The check runs from the admin only.

## Edge ownership

Two systems editing cache behavior on one zone produces results nobody can explain. When the [xCloud](xCloud) integration is on and xCloud reports either its **Cloudflare Enterprise** add-on or its free edge cache, xCloud owns the edge:

- GT Performance stops sending its own automatic Cloudflare purges.
- **Connect/sync Cloudflare** and `wp gt-performance cloudflare sync` refuse to run.
- The connection check fails at **Edge ownership**.
- The health report, `wp gt-performance doctor`, and the xCloud status panel warn while direct Cloudflare is also enabled.

Disable one of the two.

## Host-managed layers

On a site behind a Cloudflare layer your token cannot address (a host-managed edge, or a proxy in another account), a purge can be accepted for your zone while visitors keep receiving a copy held by the other layer.

To see a true origin render, request the page with a cache-busting query string such as `?nocache=1` rather than re-fetching the bare URL. The origin treats an unrecognized parameter as a bypass: it renders the page fresh and answers `Cache-Control: no-store, private, max-age=0`. With **Diagnostic logging** on, the response also carries `X-GT-Cache: BYPASS` and an `X-GT-Cache-Reason` naming the parameter. If that render is current and the bare URL is not, purge the other layer from its own dashboard. See [Troubleshooting](Troubleshooting).

## Source

[CloudflareModule.php](https://github.com/wpgaurav/gt-performance/blob/main/src/Cloudflare/CloudflareModule.php) · [RuleExpression.php](https://github.com/wpgaurav/gt-performance/blob/main/src/Cloudflare/RuleExpression.php) · [RuleCompiler.php](https://github.com/wpgaurav/gt-performance/blob/main/src/Cloudflare/RuleCompiler.php) · [RuleManager.php](https://github.com/wpgaurav/gt-performance/blob/main/src/Cloudflare/RuleManager.php) · [ConnectionDiagnostics.php](https://github.com/wpgaurav/gt-performance/blob/main/src/Cloudflare/ConnectionDiagnostics.php) · [TokenProvisioner.php](https://github.com/wpgaurav/gt-performance/blob/main/src/Cloudflare/TokenProvisioner.php)

## Related

[Purging](Purging) · [CDN](CDN) · [xCloud](xCloud) · [Commerce Safety](Commerce-Safety) · [Cache Exclusions](Cache-Exclusions) · [Diagnostics](Diagnostics) · [External Services](External-Services)
