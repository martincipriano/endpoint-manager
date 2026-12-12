=== WPBuoy Endpoint Manager ===
Contributors: martincipriano
Tags: rest api, rest api security, disable rest api, endpoint manager, api security
Requires at least: 5.9
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 2.4.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

View, search, filter, and disable WordPress REST API endpoints. Reduce your attack surface and log blocked requests — no code required.

== Description ==

Every plugin and theme you install registers REST API endpoints. Most are public by default — including the ones your site never uses.

Unused endpoints are unnecessary exposure. They reveal information about your stack, invite probing, and become liabilities when a vulnerability is discovered in a plugin you forgot to audit.

WPBuoy Endpoint Manager gives you a clear view of every endpoint on your site and a one-click toggle to disable the ones you don't need.

**See your full API surface**
Every REST API endpoint from WordPress core, plugins, and themes in one organized view — grouped by namespace, with a count of how many are currently disabled.

**Block endpoints instantly**
Toggle any endpoint off and it returns a 403. No code, no rules, no guesswork. One click.

**Preview before you block**
Click the preview icon on any endpoint to fetch its live REST API response in an inline modal — without leaving the admin. For dynamic routes, the modal fills in parameter values for you. Know exactly what you're disabling before you disable it.

**Search and filter your endpoints**
Find any endpoint instantly with keyboard search (Ctrl/Cmd+F) and result highlighting. Filter by status, route type, method, or namespace to focus on what matters.

**Security logging**
Every blocked request is logged with IP address, endpoint, user agent, and timestamp — so you always know what's being probed. Filter logs by search term, IP, endpoint, or date range. Logs auto-clean after 30 days by default (adjustable from 7 to 90 days).

**Clean and accessible**
Built to WordPress admin standards. Fully keyboard-navigable with screen reader support.

= Who it's for =

Agencies hardening client sites. Developers locking down staging environments. Site owners running WooCommerce, membership, or any setup where REST API exposure is a real risk.

= Go further with Pro =

WPBuoy Endpoint Manager Pro adds:

* Configurable block response — choose the status code and message that blocked requests return
* Global rate limiting — cap the total number of REST API requests per time window
* Per-endpoint rate limiting — set independent limits on individual routes
* IP Block List — manual blocking, auto-block IPs that exceed rate limits, and an allowlist for trusted IPs
* CSV export of security logs
* Automatic plugin updates
* Priority support

[Learn more about Endpoint Manager Pro](https://wpbuoy.com/plugins/endpoint-manager/)

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/wpbuoy-endpoint-manager` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress
3. Use the Endpoints screen in the WordPress admin menu to configure the plugin
4. Toggle endpoints on/off as needed

== Frequently Asked Questions ==

= Will disabling endpoints break my site? =

Disabling certain endpoints may affect WordPress functionality, plugins, or themes that depend on the REST API. Always test thoroughly after making changes. We recommend testing on a staging site first.

= What exactly happens when I disable an endpoint? =

Blocked endpoints return a `403 Forbidden` response. The endpoint remains registered in WordPress — it's not removed, just inaccessible. You can re-enable it at any time from the admin screen.

= Will this affect the WordPress Block Editor (Gutenberg)? =

The Block Editor relies on several `/wp/v2/` REST API routes. Review those endpoints carefully and test on a staging site before disabling any of them.

= Can I manage endpoints from plugins and themes? =

Yes. The plugin shows all registered REST API endpoints, static and dynamic, including those from plugins and themes.

= Does this plugin work with WordPress multisite? =

Yes, but the plugin must be activated on each site individually. Network activation is not currently supported.

= Will this slow down my site? =

No. The plugin adds a minimal check at the REST API permission layer. There is no impact on front-end performance.

= Can I undo changes? =

Yes. All toggles are reversible — just re-enable any endpoint from the admin screen. If you uninstall the plugin, all settings are removed automatically.

= Do I need a license to use this plugin? =

No. Viewing, searching, filtering, previewing endpoints (static and dynamic), blocking endpoints, and reviewing security logs are all available for free. Pro features such as custom block responses, rate limiting, and IP blocking require an active license.

== Screenshots ==

1. Manage REST API endpoints — toggle routes on or off with HTTP method badges, restricted indicators, and namespace grouping.
2. Search and filter endpoints across all namespaces with live result highlighting.
3. Preview live API responses in an inline modal — auto-resolves dynamic endpoint parameters.
4. Security logs track every blocked request with IP address, endpoint, status code, and user agent.
5. Set per-endpoint rate limits directly from the endpoint row. (Pro)
6. Rate limiting, auto-block, IP allowlist, and customizable error responses. (Pro)
7. Built-in contextual help with links to the knowledge base, FAQs, and support.

== Changelog ==

= 2.4.4 =
* Fixed: the upgrade banners no longer list endpoint preview and the admin interface as Pro features — both are free
* Changed: the Security Logs date range filter is now shown by default
* Changed: the Clear Filters button now matches WordPress's button style and lines up with the other filter controls
* Updated: tested up to WordPress 7.2

= 2.4.3 =
* Security: searching the Logs could run script code carried in a logged request URL or User-Agent — search highlights no longer pass log data through HTML
* Security: a page on another site could make a logged-in administrator's browser reach blocked endpoints through the admin bypass — the bypass now only trusts the login cookie on same-site requests
* Fixed: blocks on routes with nested patterns (such as the plugins, themes and templates endpoints) never took effect — routes are now matched exactly the way WordPress matches them
* Fixed: WordPress's own internal REST calls, and those of other plugins, made while handling a request were blocked and logged — they're now left alone; embedded (_embed) requests to blocked routes are still blocked but no longer logged separately
* Fixed: a /batch/v1 request touching a blocked route could crash the whole batch on WordPress 7.x, and an _embed touching one crashed the request on WordPress before 6.2
* Fixed: saving Manage Endpoints dropped blocks on routes from deactivated plugins — they're now kept, and the page lists them in a notice
* Fixed: on a translated admin, the Logs and Settings scripts didn't load and default hidden columns didn't apply
* Fixed: Manage Endpoints no longer fails when another plugin registers a route with an invokable-object permission callback
* Changed: deleting the free plugin while Pro is installed now leaves the shared block list, settings and logs in place
* Changed: requires WordPress 5.9 or later

= 2.4.2 =
* Fixed: the Manage Endpoints page was very heavy to load (several MB of HTML on larger sites) because every route repeated the same inline icons — icons are now shared, making the page much lighter
* Fixed: Logs date-range filtering compared dates in the wrong timezone — it now uses your site's timezone
* Fixed: the Logs "Time" column now also shows the exact date and time in your site's timezone under the relative time
* Fixed: the Method filter offered GET but GET was never shown on the endpoint rows — it now appears as a badge like the other methods
* Fixed: block-list patterns that merely looked like valid expressions but would never match a real route (such as .*) are now rejected with a notice instead of being silently saved
* Fixed: a negative or blank page number or "items per page" value on the Logs page could produce an empty or unexpected page — values are now clamped to sensible limits
* Changed: faster Logs filtering on larger sites, via a new database index; the saved endpoint list no longer loads on every page of your site

= 2.4.1 =
* Fixed: a blocked endpoint could be reached by changing the case of a single character in the URL (e.g. /wp/v2/Users instead of /wp/v2/users)
* Fixed: blocking an endpoint could also block WordPress's own internal use of it (e.g. the block editor), breaking admin functionality with no indication this plugin was the cause
* Fixed: after searching or filtering on the Logs page, the User Agent column could reappear even when hidden via Screen Options, misaligning the table
* Fixed: uninstalling the plugin left rate-limit/role-bypass settings and a per-user Logs preference behind instead of fully cleaning up

= 2.4.0 =
* Added: Logs page now searches, filters, and paginates instantly via AJAX, replacing the old load-up-to-500-rows-then-filter-client-side approach
* Added: Columns & Filters panel on the Logs page — choose which columns and filters are visible
* Added: Filters panel on the Endpoints page — choose which filters are visible, plus a new Restricted filter
* Changed: Logs "Status" column renamed to "Response Code" for clarity
* Added: "Activity (Pro)" icon on the Endpoints list, previewing Pro's activity-tracking feature

= 2.3.1 =
* Fixed: bulk-blocking a namespace could leave some endpoints enabled — route patterns containing %, @, or " (e.g. core's global-styles routes) were silently dropped during save
* Changed: Import Configuration now opens a file picker and uploads immediately on file selection, instead of a separate submit step
* Changed: Export section labeling simplified
* Fixed: Save Changes button now stays visible at the bottom of the screen when a namespace is expanded, instead of requiring a long scroll

= 2.3.0 =
* Added: Export/Import Configuration tab — export blocked endpoints and settings as JSON, import with route validation and a skip-count summary
* Added: automatic log cleanup now runs via WP-Cron in Free (previously manual clear only); retention configurable 7-90 days
* Changed: Admin Bypass generalized to a role-based bypass list (previously administrator-only)
* Fixed: dormant-mode Pro-detection now checks the correct Pro plugin path

= 2.2.0 =
* Added: namespace bulk-toggle switch to block or unblock every endpoint in a namespace at once
* Added: visual indent and tree connector lines to group endpoints under their namespace
* Updated: admin bypass note copy made more actionable

= 2.1.0 =
* Added: dynamic route blocking with regex support in the free version
* Added: interactive parameter input modal for dynamic endpoint preview
* Added: admin bypass note in the preview modal linking to Settings
* Added: real available ID resolution for dynamic endpoint preview
* Fixed: regex named groups preserved correctly when saving blocked endpoints
* Fixed: corrupted stored patterns (missing backslash in \d) repaired at runtime
* Fixed: route label HTML escaping in search highlighting
* Fixed: admin bypass note styling — color, margin, and placement

= 2.0.1 =
* Fixed: unsaved-changes warning no longer triggers when saving the form
* Fixed: upgrade banner primary CTA button background
* Updated: readme short description trimmed to meet WP.org 150-character limit

= 2.0.0 =
* Added: HTTP method badges on endpoint rows
* Added: security logs page with IP, endpoint, status, and user agent tracking
* Added: contextual help tab with KB-linked sections (Getting Started, Features, Troubleshooting)
* Added: upgrade banner for Pro upsell
* Updated: description, short description, FAQs, and Pro feature list
* Updated: screenshots (7 total, including Pro upsell)
* Removed: admin sidebar (replaced by help tab)

= 1.1.4 =
* Updated: WP.org listing copy — rewritten description, short description, and Pro upsell section
* Fixed: incorrect installation directory path in readme.txt

= 1.1.3 =
* Updated: tested up to WordPress 6.9

= 1.1.2 =
* Fixed: private constructor enforces singleton pattern
* Fixed: text domain loaded via init hook to prevent early-load notices
* Fixed: comprehensive uninstall cleanup (options, transients, multisite)
* Fixed: accessibility improvements (screen-reader-text, rel attributes)

= 1.1.1 =
* Updated: sidebar "Upgrade to Pro" features list updated to match current pro feature set.

= 1.0.6 =
* Updated: standardized admin sidebar with shared WPBuoy styling

= 1.0.5 =
* Added: endpoint preview button for static routes
* Removed: "Endpoint Preview" from pro upsell (basic preview now free)

= 1.0.4 =
* Updated: standardized admin sidebar styling
* Removed: FAQ accordion widget from sidebar
* Fixed: removed unprefixed global JavaScript functions

= 1.0.3 =
* Added: support for all registered REST API namespaces including plugins and themes
* Fixed: endpoint sanitization uses sanitize_text_field()

= 1.0.2 =
* Fixed: sanitize POST input at point of reading
* Updated: plugin scoped to WordPress core static endpoints
* Updated: sidebar links and added FAQ widget
* Updated: tested up to WordPress 6.9

= 1.0.1 =
* Renamed to WPBuoy Endpoint Manager for clarity and uniqueness.

= 1.0.0 =
* Initial release
* Manage WordPress core REST API endpoints
* Static endpoints support
* Simple toggle interface
* Organized by namespace

== Upgrade Notice ==

= 2.4.4 =
Fixes the wording of the upgrade banners, shows the date range filter on the Logs page by default, and aligns the Clear Filters button. Tested with WordPress 7.2.

= 2.4.3 =
Security fixes for the Logs search and the admin bypass, and blocks on nested routes now take effect. Requires WordPress 5.9 or later.

= 2.0.0 =
Major update — new security logs, help tab, HTTP method badges, and refreshed WP.org listing with Pro upsell screenshots.

= 1.0.1 =
Renamed to WPBuoy Endpoint Manager.
