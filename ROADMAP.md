# Monitor 1.5.0 Roadmap

## Forward architecture — Monitor 1.6 and beyond

Proposed direction for coordination with Geeklog Core maintainers; no Core implementation or release commitment is implied.

Monitor remains an optional, specialized observability plugin. Prefer progressively moving generic extension-management responsibilities to Geeklog Core rather than making Monitor a bundled Core plugin.

- Core should own installed plugin/theme inventory, official catalog discovery, metadata/cache, version and dependency checks, compatibility and extension-management APIs/UI.
- The native Updater should own trusted package retrieval, signature verification, explicit installation/update operations for Core, plugins and themes, backups, migration, rollback and audit logs. Preserve user configuration, theme customizations and multisite isolation.
- Monitor should own site health, diagnostics, bounded log analysis, event correlation, performance/resource observations, scheduled-task health, alerts, reports and recommendations. Ban retains enforcement; GUS retains its collection responsibilities where applicable.
- Reuse existing plugin.json manifests and catalog code; audit contracts before extracting services. Consume Core capabilities when available, with capability detection and backward-compatible fallback on older supported installations. Keep existing read-only catalog/status functionality and service contracts until replacements are validated; do not reintroduce executable deployment in Monitor.
- After Geeklog 2.2.3 final, consolidate the official compatibility registry and audit shared services. Subsequent Core releases may progressively adopt extension management and plugin/theme updates; exact milestones require upstream agreement. Monitor 1.6.0 security/diagnostic work and existing release gates remain independent of this migration.
- Verify runtime support policy separately; historical compatibility claims below are not expanded by this roadmap. Test API parity, missing Core capabilities, upgrade/retry, permissions, CSRF, privacy and multisite behavior before retiring any legacy implementation.

## Vision

Monitor 1.5.0 builds on the 1.4.0 modernization baseline with reliability, configuration UX and plugin-catalog improvements.

The objective is not to turn Monitor into a collection of unrelated administration tools. Monitor should become the reference Geeklog plugin for **site health, diagnostics, operational security monitoring, alerts and actionable recommendations**.

The guiding model is:

> **Observe -> Diagnose -> Alert -> Recommend -> Act only when explicitly requested**

Monitor should prefer read-only observation and diagnostics. State-changing actions must be deliberate, permission-checked, CSRF-protected and narrowly scoped.

Compatibility target:

- Geeklog **2.1.1 through 2.2.2**
- PHP **5.6 through 8.1**

New code must use the common safe subset of those versions unless Monitor explicitly changes its support policy later.

---

# Current stabilization status

The 1.4.0 modernization baseline has now been validated on real Geeklog installations.

Validated in September 2026:

- [x] Monitor installs and operates on Geeklog 2.1.1;
- [x] Monitor admin pages operate on Geeklog 2.2.2;
- [x] Monitor Configuration opens correctly on Geeklog 2.2.2;
- [x] the Geeklog 2.2.x `COM_createHTMLDocument()` rendering path is used instead of removed `COM_siteHeader()` / `COM_siteFooter()` APIs;
- [x] the native configuration hierarchy follows the official Polls pattern: `subgroup -> tab -> fieldset -> settings`;
- [x] text configuration fields use `selection_array = NULL` rather than an invalid numeric selection id;
- [x] existing malformed Monitor 1.4.0 configuration rows can be repaired idempotently before Geeklog builds the configuration UI;
- [x] configuration language metadata is available to the Geeklog 2.2.x autocomplete/configuration UI;
- [x] PHP 5.6 syntax CI passes;
- [x] PHP 8.1 syntax CI passes;
- [x] security/API regression guard passes;
- [x] installable archive generation passes;
- [x] the generated archive excludes dotfiles and dot-directories;
- [x] the generated archive is committed under `dist/` and also published as a GitHub Actions artifact.

Still requiring dedicated validation before declaring every release gate complete:

- [x] Ban-present runtime integration test;
- [x] complete scheduled-task runtime test;
- [x] two-site shared-files/multisite upgrade test;
- [ ] interrupted database migration/retry test on a disposable installation.

The Geeklog configuration lessons discovered during this work have also been incorporated into the development memorandum, using the official Polls plugin and Geeklog `ConfigInterface`/`config.class.php` as reference implementations.

---

## Design principles

### 1. Monitor first, modify second

The dashboard should explain what is wrong before offering to change anything. Automatic changes to plugin files, logs, images, configuration or security state should not happen simply because Monitor detected an issue.

### 2. Remove historical duplication

Monitor should remove or reduce functionality that overlaps with Geeklog Core or specialized plugins where a maintained API or dedicated plugin is the better owner.

### 3. Small, testable responsibilities

Large controllers should progressively be split into focused helpers/services while keeping the plugin understandable and PHP 5.6 compatible. Avoid creating a framework inside the plugin.

### 4. Safe by default

- validate all input;
- escape output for its rendering context;
- use Geeklog ACL checks for privileged operations;
- use Geeklog CSRF tokens for state-changing actions;
- require POST for mutations;
- keep TLS certificate verification enabled;
- do not trust proxy-supplied IP headers by default;
- never block PHP workers with artificial sleeps;
- do not silently transmit site information to third parties.

### 5. Multisite-aware

Plugin files may be shared while database/configuration state is site-specific. Monitor must operate only in the active site's context, derive paths from active `$_CONF`, avoid modifying sibling sites, tolerate previous persisted state during upgrades and keep migrations restartable.

---

# Positioning: Monitor and Ban

Monitor must not become a second full Ban plugin.

## Monitor owns

- health and diagnostic checks;
- security observations and counters;
- log/event correlation;
- severity classification;
- alerts and recommendations;
- Ban capability/status visibility;
- explicit requests to Ban through an isolated adapter when supported.

## Ban owns

- persistent allow/deny rules;
- IP/range/CIDR matching;
- User-Agent/Referer/Script blocking;
- whitelist semantics;
- TTL enforcement;
- external block-list enforcement;
- final access-denial decisions.

Ban remains optional because Monitor supports Geeklog 2.1.1 while current Ban releases require newer Geeklog versions.

During the 1.4.0 transition, legacy `monitor_ban` data remains readable, but Monitor no longer expands its own general-purpose automatic ban engine.

---

# Phase 0 - Baseline and regression inventory

- [x] inventory major administration actions and unsafe historical behaviour;
- [x] inventory filesystem/log/image operations;
- [x] inventory Monitor database/configuration state;
- [x] identify historical third-party telemetry;
- [x] identify hard-coded legacy integrations;
- [x] establish Geeklog/PHP compatibility targets;
- [x] add PHP 5.6 / 8.1 CI syntax coverage;
- [x] add security/API regression guards.

Runtime matrix:

| Geeklog | PHP | Status |
|---|---:|---|
| 2.1.1 | 5.6-compatible code | validated for Monitor installation/runtime |
| 2.1.1 | 7.x/8.x where Geeklog supports it | expected from common code path |
| 2.2.2 | 8.1 | validated for Monitor admin/configuration runtime |

---

# Phase 1 - Security baseline (P0)

## Client IP handling

- [x] use `REMOTE_ADDR` as the default source;
- [x] validate IPs with `FILTER_VALIDATE_IP`;
- [x] do not trust `HTTP_CLIENT_IP` / `X-Forwarded-For` automatically;
- [x] avoid interpolating unvalidated IP data into SQL;
- [ ] add trusted-proxy configuration only if a real requirement appears.

## Request blocking and mutations

- [x] remove historical `sleep(60)` behaviour;
- [x] use immediate denial for retained explicit legacy banned records;
- [x] keep expensive legacy scans out of frontend request paths;
- [x] use ACL checks on Monitor administration;
- [x] protect log clearing with POST + Geeklog CSRF token;
- [x] remove state-changing plugin deployment/update actions from the Monitor dashboard.

## Network/privacy

- [x] remove TLS verification bypass from the old updater path by removing that deployment path;
- [x] remove historical third-party upgrade telemetry email;
- [x] avoid automatic executable-code deployment from normal Monitor requests.

## Output safety

- [x] escape log content before HTML rendering;
- [x] bound log reads;
- [x] constrain selectable log files to the configured log directory.

---

# Phase 2 - PHP 5.6-8.1 correctness (P0)

- [x] initialize previously unsafe variables;
- [x] remove unquoted `fopen(..., a)` usage;
- [x] replace deprecated/unsafe historical date handling with compatibility helpers;
- [x] guard relevant superglobal accesses;
- [x] remove the obsolete image resize path containing the `$hreight` defect;
- [x] preserve PHP 5.6-compatible syntax;
- [x] PHP 5.6 lint passes in CI;
- [x] PHP 8.1 lint passes in CI.

---

# Phase 3 - Remove legacy attack surface and code (P0/P1)

- [x] remove bundled TimThumb;
- [x] remove `admin/timthumb-config.php`;
- [x] remove the legacy `SimpleImage` resize helper;
- [x] remove remote image-fetch/webshot responsibilities;
- [x] remove or isolate historical hard-coded plugin integrations that do not belong in Monitor;
- [x] introduce an isolated Ban adapter instead of Ban-table coupling.

Image management direction: Monitor detects oversized images and recommends action. It does not silently resize or convert source images.

---

# Phase 4 - Database, configuration and persistence modernization (P1)

## Legacy security table

- [x] preserve legacy `monitor_ban` data through the transition;
- [x] stop treating it as a general replacement for Ban;
- [x] migrate retained table to InnoDB where required;
- [x] add useful indexes;
- [x] make the 1.4.0 table migration idempotent/retryable;
- [ ] decide in a later release whether the legacy table can be retired completely.

## Geeklog native configuration

- [x] use `config::get_instance()` and `get_config('monitor')`;
- [x] use the official configuration hierarchy `sg_main -> tab_main -> fs_main -> settings`;
- [x] use `NULL` for `selection_array` when no selection list exists;
- [x] provide `$LANG_configsections`, `$LANG_configsubgroups`, `$LANG_tab`, `$LANG_fs` and `$LANG_confignames` metadata;
- [x] support `english.php` and `english_utf-8.php` loading paths;
- [x] repair previously persisted malformed 1.4.0 configuration rows on Geeklog 2.2.x;
- [x] validate the configuration page on Geeklog 2.2.2 with PHP warnings enabled.

The canonical implementation reference is the official Geeklog Polls plugin plus the core `ConfigInterface` and `config.class.php` contract.

---

# Phase 5 - Monitoring engine (P1)

Implemented baseline:

- [x] common health result/status model;
- [x] Geeklog version check;
- [x] PHP version check;
- [x] path checks;
- [x] disk-space diagnostic where available;
- [x] Monitor code/persisted-version visibility;
- [x] Ban capability/status check;
- [x] read-only oversized-image diagnostic with bounded scan;
- [ ] scheduled-task last-run state;
- [ ] HTTPS/site URL consistency diagnostic;
- [ ] stale obsolete-file diagnostic.

Oversized image scanning is bounded and read-only; a future detailed inventory should preferably be scheduled/cached rather than repeatedly scanning large image trees from the dashboard.

---

# Phase 6 - Reference dashboard (P1)

- [x] focused Overview view;
- [x] environment/health information;
- [x] Logs view;
- [x] read-only Plugins view;
- [x] homogeneous plugin cards: icon/name header, state badges on a dedicated row, compact metadata;
- [x] stack Installed / Latest version in one block and normalize display versions by stripping a leading `v`;
- [x] hide redundant runtime requirements on current/ahead standalone plugins; show them when evaluating an available update;
- [x] use a single icon resolver (`plugin-icons.php`) and avoid duplicated server/client icon rendering;
- [x] keep requirement/compatibility presentation server-owned to avoid duplicate metadata blocks;
- [x] show compatibility badges only when an update is available, including explicit incompatible/unknown states;
- [x] show pre-install compatibility and declared Geeklog/PHP requirements on Discover plugin cards using remote `plugin.json` metadata;
- [x] Discover cards also resolve the latest compatible release when the newest release targets a newer Geeklog/PHP runtime, while retaining the newest overall release as secondary information;
- [x] Discover compatibility is release-oriented: evaluate stable releases first and use default-branch `plugin.json` only as fallback metadata;
- [x] inline the compatible release requirements on the `Latest compatible version` line to avoid duplicate requirement rows;
- [x] distinguish `Requirements not declared` (manifest exists without requirements) from `Metadata unavailable` (no usable `plugin.json`), without inferring compatibility from README text;
- [x] recognize Geeklog Core-bundled plugins in the same Installed plugins list;
- [x] distinguish `distribution_source = core|standalone` for Agent/Eclipse/Hub;
- [x] resolve Core plugin metadata from local/remote `autoinstall.php` without executing plugin code;
- [x] report newer bundled versions as `core_update` / “Available with Geeklog update”, never as an independent plugin update;
- [x] hide standalone version link for Core plugins and keep only `Open Core plugin`;
- [x] simplify Core cards to a single-line `Version · Geeklog` summary when current, and `Installed / Available with Geeklog <version>` when a Core update exists;
- [x] Security view;
- [x] Ban capability visibility;
- [x] Geeklog 2.2.2-compatible rendering using `COM_createHTMLDocument()`;
- [x] real-runtime validation on Geeklog 2.1.1 and 2.2.2;
- [ ] move more presentation markup into `.thtml` only where it materially improves maintainability.

---

# Phase 7 - Safe log viewer (P1)

- [x] allowlisted log directory/files;
- [x] prevent arbitrary path access;
- [x] bounded tail reads;
- [x] HTML escape log content;
- [x] clear only by explicit POST + CSRF;
- [x] never clear a log merely because it was emailed;
- [x] render archive catalogue through Geeklog `ADMIN_simpleList()`;
- [x] sortable archive columns for date, log name and size;
- [x] open archive preview as a dedicated same-tab detail view with explicit back links;
- [ ] optional search/filter;
- [ ] optional severity filtering;
- [ ] optional explicit download action.

---

# Phase 8 - Alerts and state changes (P2)

Target design remains transition-based alerting rather than repeated spam:

```text
OK -> WARNING : notify
WARNING -> WARNING : no duplicate notification
WARNING -> ERROR : notify
ERROR -> OK : optional recovery notification
```

- [ ] persistent alert-state model;
- [ ] low disk alert;
- [ ] scheduled task staleness alert;
- [ ] rapidly growing error-log alert;
- [ ] security-event threshold alert;
- [ ] optional recovery notifications.

---

# Phase 9 - Plugin update advisor (P1/P2)

The old executable-code updater has been removed from the admin workflow.

- [x] show local plugin/version state read-only;
- [x] do not deploy code from a normal Monitor request;
- [ ] add safe remote release metadata discovery if operationally useful;
- [x] evaluate Geeklog/PHP compatibility metadata from remote `plugin.json`, with default-branch fallback when a release/tag manifest is unavailable;
- [x] resolve the latest compatible standalone release when the newest release targets a newer Geeklog/PHP runtime;
- [x] distinguish `current_compatible` (“Up to date for this Geeklog”) from a genuinely actionable update;
- [x] preserve both `latest_compatible_version` and `latest_overall_version` for Agent/Eclipse/Hub;
- [x] use bounded release compatibility discovery (maximum 10 stable releases) with source priority: tagged `plugin.json`, tagged `autoinstall.php`, release metadata, asset filename;
- [ ] link to source/release and recommend an action.

A dedicated updater/deployment component remains preferable to rebuilding deployment responsibilities inside Monitor.

---

## 1.5.0 release additions

- [x] fix plugin reactivation table-prefix scope;
- [x] add native Geeklog Configuration tooltips for Monitor settings;
- [x] add an idempotent same-version 1.5.0 configuration repair path so early 1.5.0 installations do not require a version bump;
- [x] adapt GitHub tag-cache freshness to authentication state (4 h anonymous, 1 h authenticated) while preserving explicit refresh;
- [x] sort Discover plugins alphabetically;
- [x] keep dist limited to the current installable archive and make concurrent archive publication safe.
- [x] integrate the completed 13-language UTF-8 set from the historical `lang` branch on top of the merged 1.5.0 baseline, with key/placeholder parity checks;

## Geeklog 2.2.2 persistent data safeguard (implemented on develop-1.6.0)

- [x] Store Monitor change snapshots and dated log archives outside the Geeklog `path_data` cache-clear target.
- [x] Preserve existing per-site identifiers and copy legacy data without deletion.
- [x] Stop the affected storage operation on migration failure.
- [x] Document per-site backup, migration verification and rollback in [docs/PERSISTENT-STORAGE-1.6.0.md](docs/PERSISTENT-STORAGE-1.6.0.md).
- [ ] Verify on a backed-up live Geeklog 2.2.2 site before Clear Cache.
- [ ] Validate PHP 5.6 and 8.1 compatibility and simultaneous multisite upgrades in CI.

## Monitor 1.6.0 proposal — portable hosting and process diagnostics

Status: **planned, not implemented**. Development branch: `develop-1.6.0`. Keep the 1.5.0 stabilization and published archives unchanged.

### Purpose and scope

Investigate anomalous server/application activity affecting Geeklog, including lingering FFmpeg encoders, overlapping cron executions and runaway PHP jobs. Follow the Monitor principle **Observe → Diagnose → Alert → Recommend → Act only when explicitly requested**. Monitor must not become a host-control panel, terminate arbitrary processes or replace specialized plugin responsibilities.

### Hosting compatibility and capability detection

- [ ] Build a read-only capability inventory: PHP configuration, disabled functions, `open_basedir`, disk metrics, process listing availability, PHP-FPM/Apache restrictions, optional CLI and cron capabilities.
- [ ] Detect shared hosting, container/VPS or dedicated environments heuristically, but decide individual check support from tested capabilities rather than presumed hosting type.
- [ ] Mark each metric `ok / warning / error / unavailable`; never interpret unavailable as healthy or no processes found.
- [ ] Support Linux account-scoped process inspection only when explicitly enabled and permitted. Avoid assuming `ps`, `/proc`, `/bin/kill`, systemd or shell access. Non-Linux hosting receives portable PHP/Geeklog checks.
- [ ] Ensure checks remain bounded in time and cost; cache process inspections and prohibit shell probes in every web request.
- [ ] Scope observations to the current hosting account and active Geeklog site; never display command-line secrets, credentials or stream keys. Multiple Geeklog sites under one account require attribution or an explicit account-wide label.
- [ ] Preserve Geeklog 2.1.1–2.2.2 / PHP 5.6–8.1 compatibility policy until explicitly updated.

### Diagnostics and detection

- [ ] PHP/application: repeated warnings/fatals, recent log spikes, oversized logs, unresponsive endpoints and failed scheduled jobs.
- [ ] Cron: heartbeat/last-run and overlapping execution using cooperative locks/markers; report unknown when no instrumentation exists.
- [ ] Runtime: disk space, DB responsiveness, persistent PHP jobs and optional CPU/memory/load only when trustworthy account-level counters exist.
- [ ] Process scanner: detect owned long-running FFmpeg and other explicitly configured processes, compare with provider-declared desired state, and flag possible orphans after a grace period and two observations.
- [ ] Radio integration via an optional read-only capability/service contract exposing Studio/manual/scheduled encoder expected state, session identifier and health; no direct access to Radio internal tables or assumption that Radio is installed.
- [ ] Distinguish `declared live`, `actual process observed`, `unconfirmed`, `possible orphan`, `probe unavailable` and `stop failed`. A process alone is not proof of a live YouTube ingest.
- [ ] Detect sudden increases relative to a rolling baseline instead of fixed thresholds only, with configurable thresholds, suppression and cooldown to avoid noisy alerts.
- [ ] Collect structured snapshots through bounded Geeklog scheduled tasks; show last successful check time and stale-data warnings.

### Administration and alerts

- [ ] Add a Server / Hosting Diagnostics tab with a concise health summary, per-check source/capability, last observation time and recommendations.
- [ ] Add optional admin-only site-wide incident indicator for genuine warning/error conditions, with no permanent green banner; it must not leak sensitive data on public pages.
- [ ] Reuse Monitor's transition-based alerts and optionally Hello notifications, rate-limited and triggered on state changes rather than each cron tick.
- [ ] Provide safe diagnostics/export for support, redacting filesystem secrets and process arguments.
- [ ] Never automatically kill an unknown process. Any future targeted stop must be separately designed with ownership verification, CSRF, explicit confirmation and audit logging; excluded from the 1.6.0 baseline.

### Validation and release gates

- [ ] Test environments: shared Linux with shell functions disabled; shared Linux with account `ps`; Linux VPS/container; Windows or non-POSIX hosting without process probing.
- [ ] Test false positives: FFmpeg belongs to another authorized stream, PID reused, zombie process, other-site process, unavailable `ps`, cron race, empty logs and delayed recorder shutdown.
- [ ] Test installation/upgrade, multisite isolation, permissions, overhead, PHP 5.6 / 8.1 lint and optional integrations without Radio or Hello installed.
- [ ] Keep diagnostic APIs read-only and redact all process command arguments and stream keys in responses and logs.

---

## Post-1.5 diagnostic roadmap

### Language integration

The 13 additional UTF-8 translations are integrated from the 1.5.0 baseline. Retain language key and placeholder parity checks in CI.

### Advanced log analytics (1.6.0)

Status: **planned**. Related core issue: [Geeklog #1331](https://github.com/Geeklog-Core/geeklog/issues/1331). Core owns log production, timestamp standards, sanitization and HTTP/resource handling; Monitor owns advanced analysis and remains compatible with older Geeklog versions. No dependency on Geeklog 2.2.4 for the initial analyzer.

#### P1 — Collection and classification

- [ ] Extend the existing Logs view, initially for `404.log` and `error.log`, then optionally `access.log`, `spamx.log`, `recaptcha.log` and other explicitly allowlisted plugin logs.
- [ ] Parse legacy localized timestamps (including malformed month abbreviations where unambiguous) and ISO 8601 with timezone; flag unknown formats and do not invent timestamps.
- [ ] Classify 404s as potential internal broken links, external/missing content, standard resource discovery (sitemap, feeds, favicons, well-known files), suspicious probes (e.g. shell/webshell), and unknown; do not infer intent or verified bot identity from a user agent or referrer alone.
- [ ] Normalize and group URLs without losing meaningful distinctions; redact sensitive query values and avoid exposing credentials or tokens.
- [ ] Classify PHP errors by severity and recurring signature, with source file/line when available; distinguish fatal errors, warnings, deprecations and notices.
- [ ] Preserve underlying logs and legitimate 404 responses; classification must not suppress security evidence.

#### P1 — Dashboard and actionable diagnostics

- [ ] Add summary counters and trends for daily, weekly, monthly and custom periods; show counts by category, severity, source and log type.
- [ ] Rank recurrent URLs, referrers and error signatures; display occurrence count and first/last observed time.
- [ ] Filter by period, log, category, severity, URL/referrer and text; paginate results and provide drill-down into safely escaped original entries.
- [ ] Highlight potential internal broken links (including malformed article IDs such as `/article.php/null`), recurring application errors, abnormal log growth and suspicious request patterns.
- [ ] Recommend investigation, link correction, resource alias or redirect only when appropriate; never automatically create redirects, ban clients, delete entries or modify content.
- [ ] Make the dashboard useful at a glance, with explicit distinction between no events, unavailable logs, incomplete history and parsing failures.
- [ ] Provide an optional sanitized CSV or diagnostic-report export, permission-checked and protected against spreadsheet formula injection.

#### P2 — History, performance and alerts

- [ ] Use bounded, site-scoped incremental processing with cached aggregates and scheduled tasks; do not rescan all logs on every dashboard request.
- [ ] Handle rotation, truncation, missing files, partial writes and repeated jobs without double counting; record coverage, last successful scan and stale-data status.
- [ ] Define configurable retention and storage limits with privacy-conscious aggregation and no cross-site mixing; use Monitor 1.6.0 persistent storage conventions.
- [ ] Detect spikes against a rolling baseline and configurable thresholds; notify on state transitions with cooldown, deduplication and optional recovery notifications.
- [ ] Integrate optional Hello notifications and Ban recommendations through existing capability boundaries; no automatic enforcement or dependency on either plugin. Reuse the existing Ban adapter and native service mechanism rather than a new integration framework. Monitor owns historical diagnostics and review-only evidence; Ban owns enforcement, policy and real-time security counters.
- [ ] Extend `monitor.logs.summary` with bounded, permission-checked read-only aggregates, preserving backwards compatibility for Eclipse, Hub and Agent. Use scheduled/cached classified log evidence, with source, time window, freshness, coverage and explicit unavailable status. Reuse this service for optional Ban diagnostics; add a separate capability only if a demonstrated need cannot fit the existing service. No raw log exchange, synchronous log scanning for Ban, duplicate GUS traffic collection, cross-site access, or new registry/broker. Overlapping observations must not be summed; keep recommendations review-only.

#### P1 — Multisite 404 investigation

- [ ] Separate missing editorial images, malformed article/page routes, Apple touch icons, conventional RSS/sitemap discovery, nested WordPress manifest probes and shell/webshell probes; retain unknown and ambiguous categories.
- [ ] Group repeated requests by site/host, URL, referrer and optionally validated client IP, with privacy-safe identifiers and bounded retention; distinguish reported referrer from verified internal link.
- [ ] Highlight cross-site referrers and image paths, literal ellipses or possible truncation, and repeated missing assets. Never guess the replacement URL.
- [ ] Optionally import explicitly configured, readable per-site Apache logs (including 403 responses blocked before Geeklog); separate source coverage and avoid double-counting correlated events. Never assume access on shared hosting.
- [ ] Compare equivalent before/after periods and category rates, distinguishing blocked requests from corrected resources; preserve genuine 404s and security evidence.
- [ ] Provide actionable, review-only suggestions for content repair, exact server filters or per-site Routing Manager redirects ([Geeklog #1332](https://github.com/Geeklog-Core/geeklog/issues/1332)); no automatic enforcement or .htaccess writes.
- [ ] Create synthetic regression fixtures covering suspicious probes, ambiguous requests, standard resource discovery and missing editorial images. Test grouping and classification without trusting user-agent identity.

#### Validation

- [ ] Public fixtures and documentation must contain only synthetic or properly anonymized data; exclude production identifiers, operational details, private repository references and confidential security findings.
- [ ] Validate classification against synthetic fixtures covering article routes, standard resource requests and ambiguous exploration requests.
- [ ] Test large and rotated logs, malformed timestamps, malicious control characters, XSS and CSV injection, permissions, privacy, site isolation and processing limits.
- [ ] Validate on supported Geeklog/PHP versions, including operation without the future core #1331 changes; keep core 2.2.4 interoperability tests separate.
- [ ] Verify UI translations and placeholder parity, document configuration, alert behavior, limitations and retention.

### Other post-1.5 diagnostics

- [ ] add a provider-aware SEO diagnostic view for missing, unusually short/long or duplicate metadata without hard-coding third-party plugin SQL;
- [ ] add language-package diagnostics for missing/incomplete files and placeholder mismatches by reusing shared language-audit conventions;
- [ ] add orphaned-plugin diagnostics for database registrations whose plugin files are missing, with explicit inventory and confirmed cleanup only;
- [ ] keep marketing/content-cluster relationship ownership in Hub; Monitor may only expose diagnostics about missing relationship capabilities or unlinked content.

# Phase 10 - Scheduled tasks (P1)

## Configurable log report frequency — request 2026-12-20

Verified in `lib/MonitorLogRotation.php`: `MONITOR_LOG_rotateDaily()` calls `MONITOR_LOG_sendDailySummary()` after successful daily rotation; no weekly/monthly frequency selection in this path.

- [ ] Add native configuration for disabled, daily (preserve existing default), weekly and monthly email reports.
- [ ] Keep daily rotation and retention independent from reporting frequency.
- [ ] Aggregate completed previous calendar week/month archives: log sizes, line counts, issue counts, recurring patterns and links to archives. Flag missing archives and bounded/truncated scans; ensure retention covers reporting period or warn.
- [ ] Persist per-site reporting state, prevent duplicate sends, handle missed scheduled runs and delivery failures; test calendar boundaries and multisite isolation.
- [ ] Add translated configuration labels and migration tests; preserve existing recipients and non-destructive reporting.
- [ ] Evaluate critical alerts independently of digest frequency (proposal, not yet approved).

Documentation only; implementation deferred until after the Sri Lanka trip and release prioritization.





Current scheduled work includes bounded legacy-observation cleanup and diagnostic table checks.

- [x] remove destructive log-email/clear behaviour;
- [x] keep scheduled work diagnostic rather than auto-repairing database tables;
- [ ] review/limit `CHECK TABLE ... FAST` scope and MySQL-specific cost;
- [ ] add scheduled health snapshot/cache if dashboard checks become expensive;
- [ ] complete runtime scheduled-task test on both target Geeklog generations.

---

# Phase 11 - Multisite and shared-files safety (P1)

- [x] derive active paths/configuration from the current site;
- [x] keep persisted state site-scoped;
- [x] make schema migration idempotent;
- [x] avoid requiring sibling sites to upgrade simultaneously at code level;
- [x] validate two sites sharing Monitor files with separate databases/configurations;
- [x] explicitly test upgrade of site A while site B still has previous persisted state.

---

# Phase 12 - UI, templates and maintainability (P1)

- [x] remove old monolithic/unsafe updater responsibilities from the admin page;
- [x] use `COM_createHTMLDocument()` for compatible rendering across 2.1.1-2.2.2;
- [x] isolate health and Ban capability logic into helpers;
- [x] keep PHP 5.6-compatible implementation style;
- [ ] further template/controller separation where it makes the plugin simpler rather than more abstract.

Current internal separation includes:

```text
functions.inc
lib/MonitorHealth.php
lib/MonitorCompat.php
lib/MonitorConfigCompat.php
lib/MonitorBanAdapter.php
admin/index.php
```

---

# Phase 13 - Installation and upgrade quality (P1)

- [x] code version set to 1.5.0 while preserving the 1.4.0 migration path;
- [x] minimum Geeklog metadata set to 2.1.1;
- [x] sequential migration logic;
- [x] idempotent schema changes;
- [x] do not mark 1.4.0 installed until required schema migration succeeds;
- [x] preserve previous data on migration failure;
- [x] remove historical telemetry;
- [x] fresh package build validated;
- [x] configuration compatibility validated on 2.1.1/2.2.2;
- [x] idempotently add missing `github_token` configuration rows for already-installed 1.4.0 sites when Configuration is opened, independently of site language;
- [ ] execute deliberate interrupted-migration/retry test.

---

# Phase 14 - Documentation and release quality (P1)

- [x] README rewritten around Monitor's current positioning;
- [x] upgrade validation document exists;
- [x] Geeklog API compatibility notes documented;
- [x] CI/build workflows documented by repository structure;
- [x] installable archive generated under `dist/`;
- [x] configuration API lessons contributed back to the Geeklog development memorandum;
- [x] preserve `RELEASE-NOTES-1.4.0.md` as historical release documentation;\n- [x] add `RELEASE-NOTES-1.5.0.md` with the current release summary and upgrade notes;
- [ ] consider `SECURITY.md` for public release maintenance expectations.

---


# Phase 15 - Shared capabilities and consumers (P1)

Monitor follows the shared capability contract in the development memorandum rather than creating Agent-, Eclipse- or Hub-specific APIs.

- [x] declare provider roles `diagnostic` and `service` through `plugin_getcapabilities_monitor()`;
- [x] declare `monitor.health`;
- [x] declare `monitor.diagnostics`;
- [x] declare `monitor.logs.summary`;
- [x] declare `monitor.plugins.status`;
- [x] declare `dashboard.summary`;
- [x] expose a compact read-only `dashboard.summary` service for capability-aware administrative consumers;
- [x] keep all service data permission-checked and provider-owned;
- [x] keep Agent, Eclipse and Hub as consumers rather than dependencies;
- [x] add root-level `plugin.json` metadata manifest;
- [x] document the service/capability mapping in `docs/SERVICES.md`;
- [ ] validate the capability-driven Eclipse card against Eclipse 1.2 when that consumer implementation is ready;
- [ ] validate Agent discovery against the current Agent development branch;
- [ ] validate Hub interoperability audit recognition when the Hub implementation reaches that phase.

The release of Monitor 1.5.0 is not blocked by future consumer implementations as long as the provider contract remains stable, read-only and covered by CI guardrails.

---

# Features explicitly not targeted for Monitor 1.5.0

Monitor 1.5.0 is not intended to become:

- a replacement WAF;
- a full replacement for Ban;
- a SIEM/log analytics platform;
- a backup system;
- a general deployment manager;
- a multisite control plane;
- a file manager;
- an image CDN/proxy;
- an external uptime service.

---

# 1.5.0 release gates

## Security

- [x] no retained state-changing GET action in the modernized admin workflow;
- [x] CSRF protection on retained mutations;
- [x] no TLS verification bypass in retained Monitor network/deployment behaviour;
- [x] no artificial request `sleep()` defence;
- [x] safe direct client-IP handling;
- [x] safe log HTML rendering;
- [x] no silent external telemetry.

## Compatibility

- [x] Monitor runtime tested on Geeklog 2.1.1;
- [x] Monitor admin/configuration runtime tested on Geeklog 2.2.2;
- [x] PHP 5.6 lint CI passes;
- [x] PHP 8.1 lint CI passes;
- [x] no known PHP 8 warning/fatal remains in the tested normal Monitor/configuration workflows;
- [x] two-site shared-files upgrade transition test.

## Simplification

- [x] TimThumb removed;
- [x] obsolete image resizing implementation removed;
- [x] obsolete integrations removed or isolated;
- [x] legacy ban behaviour reduced/transitioned;
- [x] expensive historical frontend scans removed;
- [x] dashboard responsibilities narrowed to monitoring/diagnostics.

## Interoperability

- [x] shared capability declaration present;
- [x] `dashboard.summary` is implemented as a bounded read-only service;
- [x] `plugin.json` metadata manifest is present;
- [x] service contracts for Agent/Eclipse/Hub are documented;
- [x] no consumer-specific dependency is introduced.

## Reference-quality monitoring

- [x] structured health checks;
- [x] useful overview dashboard;
- [x] safe log viewer baseline;
- [x] bounded scheduled maintenance baseline;
- [x] actionable recommendations;
- [x] Ban integration/status visibility;
- [ ] transition-based alert engine.

---

# Longer-term direction after 1.5.0

Potential future work should be driven by operational value rather than feature count:

- stable machine-readable health summary for connectors;
- lifecycle/security events through a common Geeklog capability/event contract;
- optional Hello notification integration;
- improved plugin release compatibility metadata;
- optional modernized Ban API integration;
- exportable support/diagnostic report;
- privacy-safe trend history.

## North star

A Geeklog administrator should be able to open Monitor and answer, within a few seconds:

1. **Is my site healthy?**
2. **What requires attention?**
3. **Is anything suspicious happening?**
4. **Are my plugins/runtime compatible and up to date?**
5. **What should I do next?**

If Monitor can answer those questions reliably, safely and with little operational overhead, it becomes a reference plugin in its category without becoming unnecessarily large.
