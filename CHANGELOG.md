# Changelog

Release notes for the AlteredParadox fork of [cp6/my-idlers](https://github.com/cp6/my-idlers),
newest first. Fork releases are versioned `4.1.0+ap.N`: the upstream base version the fork was
in sync with, plus an incrementing fork revision. Each release ships a Docker image tagged
`ghcr.io/alteredparadox/my-idlers:4.1.0-ap.N` (Docker tags cannot contain `+`).

Every section opens with an **Upgrading?** callout when a release changes behaviour, the schema
or a deployment default; those callouts are summarised in the README under
[Notable and breaking changes](README.md#notable-and-breaking-changes). The dated `4.1.0` and
`4.0.0` sections at the end are upstream's changelog for the baseline this fork builds on.

## Fork revision `ap.28` — December 2026

_A security release: the Docker image moves to PHP 8.6.1, and the lockfile picks up security
updates for Laravel, Guzzle, Symfony and league/commonmark. The application's own behaviour and
schema do not change._

**Security**

* **PHP 8.6.1** base image (#181), up from 8.6.0. PHP 8.6.1 fixes four advisories; one applies
  to this image:
  * GHSA-846w-7xwm-8x7c (CVE-2026-150690, medium): OPcache shared cache type confusion can crash
    PHP workers. OPcache is enabled for php-fpm in the image
  * Not reachable here, but fixed all the same: GHSA-72xx-jh52-448m (critical, JIT; the image
    leaves the JIT disabled), GHSA-q3c8-9r63-7m6r (critical, Apache module; the image runs
    php-fpm) and GHSA-2j6r-mvv5-p6pf (medium, SOAP; the extension is not installed)
  * Dependabot did not propose this tag, so the base image was bumped by hand. The image was
    built and boot-tested locally against a fresh MariaDB, and the release workflow's dry run
    built it as well
* **Laravel 13.49** (#180), up from 13.45, which fixes five medium advisories (all fixed in
  13.46):
  * GHSA-95r9-r7qm-3h5q: memory exhaustion in validation message formatting through
    placeholders in wildcard array keys. The app validates wildcard arrays on the server form
    (disks) and the server-management API (labels)
  * GHSA-ghf7-h74p-xxrm, GHSA-584h-q53v-xhgf and GHSA-mgcq-m6gm-6rf9: HTML and URL injection
    through a trusted `X-Forwarded-Prefix` header. The app's proxy middleware does not trust
    that header, so these were not reachable
  * GHSA-4829-mfp9-g3rr: operator injection in the two-argument form of `whereRelation()`,
    `wherePivot()` and `whereNot()`, none of which the app calls
* **Guzzle 8.8.1** (#180), up from 8.6.2, with `guzzlehttp/psr7` 3.7.0. Fixes
  GHSA-jxpx-53gf-mvvw (high: a `Proxy` request header used as the HTTP proxy on CLI application
  servers; the image serves requests through php-fpm, not a CLI server) and GHSA-q8xj-qg45-4pvq
  (low: response header lines misread as separate headers)
* **Symfony 8.2.2** components (#180), up from 8.2.0, with that project's December security
  fixes for `symfony/http-foundation`, `symfony/routing` and `symfony/mime`. Most concern
  features this app does not use (HttpCache, PdoSessionHandler, DKIM signing, access_control
  rules). The two high-severity `symfony/mime` fixes, GHSA-6g86-9gc6-82p4 and
  GHSA-ccrv-mvvc-r998, are in email header encoding, which the password-reset mail goes through
* **league/commonmark 2.11.1** (#180), up from 2.10.11, for GHSA-3jp3-hwvj-8g9p (medium: a small
  Markdown table could exhaust memory). The advisory was published after Dependabot resolved
  its lockfile, so the lock was refreshed by hand before merging. The app does not render
  user-supplied Markdown

**Dependencies**

* PHPUnit 13.5.5 (development only), Monolog 3.14.0 and Carbon 3.16.1, also in #180
* DataTables 3.1.7, axios 1.22.0, sass 1.109.0 and Vite 8.4.2 (#178), with the committed bundle
  rebuilt by hand. DataTables 3.1.7 includes an upstream fix for a possible XSS when filtering
  data protected with the text renderer. Checked in headless Chromium against the previous
  bundle: DataTables ordering, Bootstrap plugins, axios, ApexCharts and the delete dialog all
  behave the same
* IBM Plex Sans 5.3.1 and IBM Plex Mono 5.3.2 font packages (#178)

**Continuous integration**

* SonarSource/sonarqube-scan-action 9.0.0 and softprops/action-gh-release 3.0.6 (#179)

## Fork revision `ap.27` — December 2026

_A security release: the lockfile picks up Laravel's and Guzzle's security updates, and the
Docker image is rebuilt on a fresh build of the same PHP 8.6.0 base image. The application's own
behaviour and schema do not change._

**Security**

* **Laravel 13.45** (#172), up from 13.43, which fixes four advisories:
  * GHSA-c25c-x5r7-2v5m (CVE-2026-142610, high): numeric validation could exhaust resources on
    input with an extreme exponent (fixed in 13.44.1). The app uses numeric validation on its
    forms and API endpoints
  * GHSA-hr84-34m6-4g4j (medium): client IP spoofing through the left-most `X-Forwarded-For`
    entry when trusted proxies are set to `*`. The app uses the client IP to rate-limit logins,
    new sessions and the API, so this matters if you set `TRUSTED_PROXIES=*`; installs that list
    their proxy's addresses, or set none, were not exposed
  * GHSA-jrc9-gpx2-4p3r (denial of service) and GHSA-c7rh-m4h3-jw44 (bypass with invalid UTF-8
    array keys), both medium, in the `distinct` validation rule, which the server-management API
    uses for its label and IP lists
* **Guzzle 8.6.2** (#172), up from 8.5.4, with `guzzlehttp/psr7` 3.6.0. Fixes GHSA-2g6w-c7gx-fxj8
  (a re-parsed URI string could bypass host-based checks, medium) and GHSA-fhrc-5gm6-wm85 (proxy
  credentials disclosed to tunnelled origins by the stream handler, low; this app configures no
  proxy)
* Dependabot's own composer update stopped at Laravel 13.44.1 and Guzzle 8.6.0, which the three
  medium Laravel advisories and the Guzzle proxy-credential advisory still affect. `composer
  audit` did not report them yet, so the lockfile was refreshed by hand before merging

**Dependencies**

* Docker base image: a new build of `php:8.6.0-fpm-alpine` (#170), same PHP version. The image
  was built and checked locally, and the release workflow's dry run built it as well
* Symfony components 8.2.0 and PHPUnit 13.5.1 (development only), also in #172
* DataTables 3.1.6 and Vite 8.4.1 (#175), with the committed bundle rebuilt by hand. DataTables
  3.1.6 includes an upstream fix for a potential XSS when unsanitised input is used for
  attributes. Checked in headless Chromium against the previous bundle: DataTables ordering,
  Bootstrap plugins, axios, ApexCharts and the delete dialog all behave the same

**Continuous integration**

* actions/setup-node 7.2.0, SonarSource/sonarqube-scan-action 8.5.1 and
  softprops/action-gh-release 3.0.5 (#174)

## Fork revision `ap.26` — November 2026

_A housekeeping release: the minimum PHP version rises from 8.4 to 8.5, so what the project
claims to support is exactly what its tests run on. Nothing in the application's behaviour or
schema changes, and the Docker image is the same PHP 8.6.0 runtime as `ap.25`._

> **Upgrading?** **PHP 8.4 is no longer supported.** If you use the Docker image there is nothing
> to do: it has run PHP 8.5 or newer since `ap.7` and runs 8.6 today. If you run the app **without
> Docker** on PHP 8.4, upgrade PHP to 8.5 or 8.6 **before** updating the code: from this release
> `composer install` refuses to run there ("Root composer.json requires php ^8.5 but your php
> version (8.4.x) does not satisfy that requirement"), so the update cannot be completed on 8.4.
> Cannot upgrade PHP yet? Stay on `ap.25`, the last release that runs on 8.4, and keep that PHP
> patched (8.4.28 or later).

**Changed**

* **The minimum PHP version is 8.5** (#168). `composer.json` required `^8.4.1` and the README
  listed PHP 8.4, but the test suite has only ever run on the Docker image's PHP version, so 8.4
  was a promise nothing checked: code using an 8.5-only feature would have passed every check and
  broken 8.4 installs. `ap.25` put the tests on PHP 8.6 and 8.5; this release makes that the
  supported range. The lockfile changes are the platform constraint and its hash only; no
  dependency version moves

## Fork revision `ap.25` — November 2026

_A security release: the Docker image moves to PHP 8.6.0, which carries PHP's 19 November 2026
security fixes, and the lockfile picks up Laravel's and Guzzle's security updates. The
application's own behaviour and schema do not change._

> **Upgrading?** The Docker image now runs **PHP 8.6** (was 8.5). Pulling the image is all a
> standard install needs. Two cases need a second look: if you build your own image on top of
> this one or load extensions of your own, rebuild them for 8.6 — the official 8.6 `fpm-alpine`
> image is also a thread-safe (ZTS) build where 8.5 was not. And if you run the app **without
> Docker**, this release does not patch your PHP for you: update it to 8.5.13 or 8.4.28 (or move
> to 8.6). PHP 8.5 remains supported and is still tested on every change.

**Security**

* **Docker base image moved from `php:8.5.12-fpm-alpine` to `php:8.6.0-fpm-alpine`** (#166). PHP
  published 17 advisories on 19 November 2026, eight of them rated critical, fixed in 8.6.0 and
  8.5.13 alike. The ones that bear most directly on this image, which serves the app through
  nginx and php-fpm, are CVE-2026-129289
  ([GHSA-qc49-hpvq-g2w6](https://github.com/php/php-src/security/advisories/GHSA-qc49-hpvq-g2w6),
  PHP-FPM request smuggling through an unread request body, critical), CVE-2026-129291
  ([GHSA-jm4m-qfqx-967m](https://github.com/php/php-src/security/advisories/GHSA-jm4m-qfqx-967m),
  PHP-FPM epoll use-after-free, high) and the use-after-free bugs in the timezone cache
  (CVE-2026-129496), magic-method backtraces (CVE-2026-129474) and session shutdown
  (CVE-2026-129481), all critical. Every image up to `ap.24` runs the vulnerable 8.5.12.
  The move is to 8.6 rather than 8.5.13 because Dependabot only ever proposes the newest PHP tag:
  it offered a release candidate of 8.6 (#164, rejected by the pinned-base-image test) and never
  offered 8.5.13, so staying on 8.5 would have meant watching for every later patch by hand.
  The new image was built and booted before release: migrations, nginx, php-fpm, the queue worker,
  the login page and the container healthcheck all behave as before
* **Laravel 13.43** (#163), which fixes six advisories published on 18 November 2026. The one
  that touches a code path this app plainly has is GHSA-cvfq-f547-rv2g (denial of service in
  email validation via oversized Unicode domains): the login and password-reset forms validate
  an email address before authentication. The other five are GHSA-hxc4-wvjf-r59p (file
  validation), GHSA-6pxv-c29g-cc5h (mass-assignment guard), GHSA-9966-43cq-4mpr (Blade dynamic
  components), GHSA-ch34-gjmh-c4hp (`Rule::exists()` / `Rule::unique()` with `where()`) and the
  low-rated GHSA-5xc4-gpwg-p8wq (Markdown). Separately from the advisories, 13.43 hardens signed
  URLs against an `expires` parameter smuggled past the expiry check, which matters here because
  the YABS ingest URLs are temporary signed URLs
* **Guzzle 8.5.4** (#163), with `guzzlehttp/psr7` 3.5.1 and `guzzlehttp/promises` 3.2.0. Fixes
  GHSA-gqx6-m769-3x35 (URI fragments sent in stream-handler request targets, low) and
  GHSA-q8h8-pjjq-cq2h (a malformed proxy URL could silently bypass the configured proxy, medium;
  this app configures no proxy), and rejects CR, LF and NUL in request methods and header fields

**Continuous integration**

* The test job now runs on **two PHP versions** (#166): 8.6, the runtime the image ships, and
  8.5, for installs that have not moved. Both run the SQLite and the MySQL suite; the 8.6 lane
  remains the required check and the one that feeds coverage to SonarQube
* SonarSource/sonarqube-scan-action 8.5.0 (#161)

**Dependencies**

* Bootstrap 5.3.9 and jQuery 4.1.0 (#162), with the committed bundle rebuilt by hand because
  Dependabot cannot run the build. Checked in headless Chromium against the previous bundle:
  jQuery, DataTables ordering, Bootstrap plugins, axios, ApexCharts and the delete dialog all
  behave the same
* Also in #163: Monolog 3.13.0, `ramsey/uuid` 4.10.0, Laravel Tinker 3.2.0, and Laravel Sail 1.71.0
  (development only)

## Fork revision `ap.24` — November 2026

_A dependency-only release: the weekly Dependabot round. Nothing in the application's behaviour,
schema or deployment defaults changes; an existing install only needs to pull the image._

**Dependencies**

* PHP base image `php:8.5.12-fpm-alpine` re-pinned to Docker Hub's rebuilt digest (#157). Still PHP
  8.5.12; the image picks up the refreshed Alpine packages underneath it
* axios 1.21.1, sass 1.108.2 and Vite 8.3.8 (#159), with the committed bundle rebuilt by hand
  because Dependabot cannot run the build. The CSS output is byte-identical. The app chunk carries
  axios 1.21.1, which times request durations with `performance.now()` where available, plus
  minifier-only rewrites from the newer Rolldown. Checked in headless Chromium against the previous
  bundle: jQuery, DataTables ordering, Bootstrap plugins, axios, ApexCharts and the delete dialog
  all behave the same
* docker/login-action 4.8.0 and action-gh-release 3.0.4 (#158, release workflow only)

## Fork revision `ap.23` — November 2026

_A dependency-only release: Laravel's security update plus the weekly Dependabot round. Nothing in
the application's behaviour, schema or deployment defaults changes; an existing install only needs
to pull the image._

**Dependencies**

* Laravel 13.42 (#152, #155). 13.40 fixes GHSA-63hm-g96r-2m2q / CVE-2026-128083 (low): output
  printed by a `Concurrency::run()` task could forge the framework's internal result message. This
  app never calls `Concurrency`, so it was not reachable here, but the lockfile now carries the
  fix. Beyond that the two releases are bugfixes: `TokenGuard::validate()` hashes the token when
  hashing is enabled, a commit that fails on a lost connection discards the PDO, `cursor()`
  respects `preventLazyLoading`, and invalid UTF-8 is substituted when encoding a JSON session
* Guzzle 8.5 and psr7 3.4 (#152), and Tinker 3.1 (#155)
* PHPUnit 13.4.7 with php-code-coverage 14.5.2 (#154, dev only), bumped by hand after Dependabot
  closed its own PR (#150) as superseded. Ignition 2.13, Whoops 2.19, Collision 8.9.6 and Sail
  1.70 (#155) are dev only as well
* DataTables 3.1.5, sass 1.107.1 and laravel-vite-plugin 3.2.1 (#151), with the committed bundle
  rebuilt by hand because Dependabot cannot run the build. The CSS output is byte-identical; the
  app chunk carries the DataTables 3.1.5 patch-level fixes. Checked in headless Chromium against the previous bundle: jQuery, DataTables ordering,
  Bootstrap plugins, axios, ApexCharts and the delete dialog all behave the same
* sonarqube-scan-action 8.4.1 (#149, CI only)

## Fork revision `ap.22` — November 2026

_A dependency-only release: the weekly Dependabot round plus the Symfony security batch published
the same day. Nothing in the application's behaviour, schema or deployment defaults changes; an
existing install only needs to pull the image._

**Dependencies**

* Symfony 8.1.11 across the board (bumped by hand on top of #144). Symfony published seven
  advisories on 4 November against http-foundation, http-kernel, routing and yaml, among them
  CVE-2026-118514 (HEAD requests bypassing method-scoped access rules) and CVE-2026-118516 (host
  placeholders matching the start of the path in compiled URL matchers). None of the affected
  code paths are reachable in this app's configuration, but the lockfile now carries the fixed
  versions rather than waiting a week for the next round
* Laravel 13.39 (#144), a bugfix release: `once()` no longer returns a cached value for a different
  object, `withoutMiddleware()` now excludes middleware with parameters, pagination counts for
  grouped union queries, `latest()`/`oldest()` with a join from a subquery, atomic writes for the
  config, route and event cache files, and `Filesystem::exists()`/`isFile()` now refuse `phar://`
  wrappers
* Guzzle 8.3.1 (#144): cookie-jar fixes for expired and same-value cookies
* PHPUnit 13.4.5 (#144, dev only), which closes CVE-2026-119193: the shared temporary-directory
  cache that let another local user run code during a test run
* axios 1.21.0 and sass 1.106.1 (#143), with the committed bundle rebuilt by hand because
  Dependabot cannot run the build: the CSS output is byte-identical and only the app chunk changed,
  verified in headless Chromium against the previous bundle (jQuery, DataTables ordering,
  Bootstrap, the delete dialog and ApexCharts all behave the same)
* follow-redirects 1.16.2 (#146), closing the one open npm advisory. A Node-side dependency of
  axios that never reaches the browser bundle
* The `php:8.5.12-fpm-alpine` base image digest was refreshed (#142); same PHP, rebuilt Alpine
  layers. Verified with a local image build and the release workflow's dry run
* `sonarqube-scan-action` 8.4.0 and `docker/login-action` 4.7.0 in the workflows (#145)
* `composer audit` and `npm audit` are both clean

## Fork revision `ap.21` — October 2026

_A dependency-only release: the weekly Dependabot round for the framework and the front-end
build. Nothing in the application's behaviour, schema or deployment defaults changes; an existing
install only needs to pull the image._

**Dependencies**

* Laravel 13.38 (#139), a bugfix release: `whereBetween` with collection bounds, `clone()` on
  relations, `ofMany()` aliases inside closures, altering SQLite tables whose foreign key targets a
  quoted table name, and the scheduler releasing its unique lock when dispatching a job fails.
  The lockfile otherwise moves only nette/schema 1.4.0 and nette/utils 4.1.6
* Vite 8.3.5 and sass 1.106.0 (#140), with the rolldown bundler at 1.2.15 underneath. The
  committed bundle was rebuilt by hand because Dependabot cannot run the build: the CSS output is
  byte-identical and the JS differs only by the newer minifier's rewrites, verified in headless
  Chromium against the previous bundle (jQuery, DataTables ordering, Bootstrap, the delete dialog
  and ApexCharts all behave the same)
* `composer audit` and `npm audit` are both clean

## Fork revision `ap.20` — October 2026

_A security rebuild of the Docker image on PHP 8.5.12, the out-of-band release that fixes two
critical vulnerabilities. Nothing in the application, its dependencies or the deployment defaults
changes; an existing install only needs to pull the image._

**Security**

* **Docker base image moved from `php:8.5.11-fpm-alpine` to `php:8.5.12-fpm-alpine`** (#136,
  contributed by [@herobrauni](https://github.com/herobrauni)). PHP's security release of
  21 October 2026 fixes two remote-code-execution bugs, CVE-2026-109618
  ([GHSA-w8hw-w9fx-j79w](https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w),
  "RCE via OOM corruption") and CVE-2026-109619
  ([GHSA-6wmf-4rv5-p3rp](https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp),
  "RCE via stale global state"), both rated CVSS v4.0 9.2 (Critical) and listed under 8.5.12 in
  the [PHP 8 changelog](https://www.php.net/ChangeLog-8.php#8.5.12) as "Avoid state corruption
  via bailout". Every image up to `ap.19` runs the vulnerable 8.5.11, so this release exists to get
  the patched runtime tagged. The pin keeps the tag-plus-digest convention: `8.5.12` resolves to
  a manifest list that Docker Hub has since republished with a different ppc64le manifest, so
  Dependabot's next docker run may offer a digest-only refresh of the same amd64 image.

**Dependencies**

* `follow-redirects` 1.16.0 → 1.16.1 (Dependabot security group, #137). A transitive dev
  dependency of the front-end build; it is not part of the published image, whose assets are
  built ahead of time and committed.

## Fork revision `ap.19` — October 2026

_A hotfix for `ap.18`, whose boot-time migration failed on every SQLite install with "attempt to
write a readonly database". MySQL installs were unaffected. Nothing else changes._

> **Upgrading?** Same schema as `ap.18`: the seedboxes migration that `ap.18` could not apply on
> SQLite runs on the first boot of this image (with `AUTO_MIGRATE=true`), including the zero-price
> placeholder for any seedbox without a pricing row described under `ap.18`. One behaviour change:
>
> * **Boot-time migrations run as `www-data`**, the user php-fpm runs as, instead of root. For
>   SQLite that means the database file and its directory must be writable by uid 82, which the
>   README's SQLite instructions already required for the app itself to work; the entrypoint still
>   re-asserts the documented ownership of `/app/database` on every boot, now before migrating.
>   Containers started with `--user` are unaffected.

**Fixes**

* **`ap.18` could not migrate a SQLite database at boot** (#134). Since `ap.15`, `/app/database` is
  sticky and group-writable and the database file belongs to `www-data`. The kernel's
  `fs.protected_regular` guard (2 on current Debian and Ubuntu hosts, and a host sysctl, so it
  applies inside the container) refuses an `O_CREAT` open of a file in such a directory by anyone
  but the file's owner, root included. SQLite always opens its database with `O_CREAT`, silently
  falls back to read-only on that refusal, and the first write fails. php-fpm never hit it because
  it is the owner; the migrate step ran as root, and `ap.18` was the first release with a pending
  migration since `ap.15`. The entrypoint now runs `artisan migrate` and the pending-migration
  check through `su-exec` as `www-data`, after re-asserting ownership. Stuck on `ap.18`? Either
  pull this image, or run the migration once by hand as the file's owner and start normally:
  `docker compose run --rm --user 82 --entrypoint php <service> artisan migrate --force`

## Fork revision `ap.18` — October 2026

_The first release driven by the weekly cloud review: its 2026-10-19 run reported eight findings,
all of which verified against the code and are fixed here, plus a dependency round that puts the
whole Symfony stack on one 8.1 line and moves the test suite to PHPUnit 13._

> **Upgrading?** One schema change: `seedboxes` gains the `id → pricings.service_id` foreign key
> (with cascade) that the other five service tables already had. `AUTO_MIGRATE=true` applies it.
> Before adding the constraint the migration gives any seedbox that has no pricing row a zero-price
> USD placeholder and logs a warning naming it, so the constraint can be created on an existing
> database; check those seedboxes afterwards and set a real price. Rolling the code back to `ap.17`
> is clean, because `ap.17` already wrote the pricing row before the seedbox row. On SQLite the
> constraint cannot be dropped again (`down()` refuses there, like the earlier catalog foreign-key
> migration). Two behaviour changes:
>
> * **The login, register and password pages send no Referer at all**: a per-page `no-referrer`
>   meta overrides the container's `same-origin` header on those pages only. A password-reset token
>   therefore never reaches a reverse proxy's access log through the page's asset loads.
>   Authenticated pages are unchanged, so `ap.17`'s failed-form fix stands.
> * **`POST /login` counts against the `credentials` rate limit** (6 a minute per client address)
>   on top of the existing lockout of 5 attempts per email. Behind a reverse proxy that budget is
>   shared by every visitor unless `TRUSTED_PROXIES` is set, as with the session limiter from `ap.16`.

**Security**

* **symfony/http-foundation 8.0.15 → 8.1.9** for CVE-2026-108082, a pre-authentication ReDoS through
  the `Cache-Control` request-header parser; symfony/yaml moves with it for CVE-2026-109413 (dev-only,
  pulled in by Sail). Neither CVE is in GitHub's advisory database, so Dependabot could not have
  delivered them; `composer audit --locked` is what catches transitive Symfony advisories (#130)
* The password pages no longer send a Referer (see the callout), and the Prometheus poll on the
  server page marks itself as an XHR so it can no longer overwrite the session's previous-URL
  fallback that a failed form redirects to (#130)
* `POST /login` joined the `credentials` throttle budget; the route had never carried a throttle,
  despite an earlier commit message claiming it did (#130)
* The Dockerfile's base images (`php:8.5.11-fpm-alpine`, `composer:2.10.3`) are pinned by digest as
  well as tag; Dependabot's docker ecosystem bumps both together (#130)

**Fixes**

* **Server disks are capped** at 64 entries and a 100,000,000 GB total, the import command's
  ceiling. Three disks at the per-entry maximum used to overflow `disk_as_gb` into a MySQL
  out-of-range 500 that SQLite hid (#130)
* **Seedboxes get the pricing foreign key** the other service tables have, so deleting a pricing row
  cascades to its seedbox and a seedbox can no longer exist without one (#130)
* **Whois fields are clipped to 255 characters** and non-scalar values dropped before they reach the
  `varchar(255)` columns, where MySQL strict mode turned an over-long `org` into a 500 (#130)

**Dependencies**

* Laravel 13.37, Guzzle 8.3, Carbon 3.15, Sail 1.69, and the whole Symfony stack on one 8.1 line,
  console included; Dependabot's own re-resolution had dropped http-foundation back to 7.4 (#131).
  setup-php 2.40.0 (#129); Vite 8.3.4 and DataTables 3.1.4 with the bundle rebuilt (#127)
* PHPUnit 13.4 (#132). Dev-only, no test changes; the constraint was widened so Dependabot now
  tracks the 13.x line
* The app's PHP constraint is `^8.4.1` (was `^8.4`), the floor PHPUnit 13 needs for a dev install.
  No runtime effect: 8.4.1 was 8.4's general-availability release

## Fork revision `ap.17` — October 2026

_A small release for one user-reported bug that had been in the image since `ap.16`'s security
round, plus the dependency updates that accumulated behind it._

> **Upgrading?** No schema change, so `AUTO_MIGRATE` has nothing to do and rolling back to `ap.16`
> is clean. One behaviour change:
>
> * **The container sends `Referrer-Policy: same-origin`** instead of `strict-origin`. Same-origin
>   requests carry the full URL as Referer again; cross-origin requests now send nothing at all,
>   which is stricter than before. If a reverse proxy in front of the container sets its own
>   `Referrer-Policy` to `strict-origin`, `origin` or `no-referrer`, remove it: it will reintroduce
>   the bug below.

**Fixes**

* **Every failed create form "redirected to the dashboard" with its errors lost** (#121, reported
  as "Can't add more than 10 idlers"). Every validation failure, and the YABS parse failure, is a
  Laravel `back()`, which redirects to the Referer URL. `ap.16`'s security round had tightened the
  image's `Referrer-Policy` to `strict-origin`, which trims the Referer to the bare origin — so a
  failed form 302ed to `/`, the one page that did not render the flashed errors. Nothing limits the
  number of servers; the reporter had hit an ordinary validation error (a hostname under five
  characters fits) and saw only a silent bounce. The password-reset form's failure path was broken
  the same way. The header is now `same-origin`; the reset-token-in-log concern that motivated the
  tightening was already covered by the access-log referer redaction. The dashboard also renders
  flashed errors now, so a `back()` that lands there behind some other path-stripping proxy is
  not silent. Regression tests pin the header, drive both failure paths behind an origin-only
  Referer, and create twelve servers (#125)

**Dependencies**

* Laravel 13.34 (#118); Vite 8.3.1, sass 1.105.1, DataTables 3.1.2 (#119); GitHub Actions pins
  (#122)
* `npm audit` is clean again: source-map-js 1.2.2 (#123) and `@parcel/watcher` 2.6.0, which drops
  the micromatch/braces chain under sass's file watcher (#124). Dev-only; the shipped bundle is
  byte-identical

**Docs**

* The release notes moved out of the README into this file, with the **Upgrading?** callouts
  summarised in the README under *Notable and breaking changes* (#117)

## Fork revision `ap.16` — September 2026

_The second Daybreak Blue batch (OpenAI's Codex security program), plus its two findings that
arrived without a patch, one of which turned out to be the most significant item in the release.
Twenty-one proposals were reviewed: seven were taken (three after rework), fourteen closed, each
with its reason on the pull request. The repository's history was also rewritten to purge a
committed inventory file; see the note below if you have a clone._

> **Upgrading?** No schema change, so `AUTO_MIGRATE` has nothing to do and rolling back to `ap.15`
> is clean. Three behaviour changes:
>
> * **New sessions are budgeted per client address**, 60 a minute. A browser that keeps its cookie
>   is exempt; only requests arriving without a usable session cookie count. Behind a reverse proxy
>   the budget is shared by every visitor unless `TRUSTED_PROXIES` is set.
> * **Authenticated pages send `Cache-Control: no-store`**, so Back after logout cannot restore an
>   inventory page from the browser cache.
> * **The Prometheus charts on the server page work in the container again.** They had been
>   loading ApexCharts from jsDelivr, which the image's Content-Security-Policy has blocked since
>   it landed; the library is now bundled.
>
> **If you have a clone or fork of this repository:** on 2026-09-26 the history was rewritten with
> `git filter-repo` to remove `servers_import.csv`, an operator inventory file committed in July.
> Every commit after that point, and every `v4.1.0+ap.*` tag, has a new hash; upstream's commits
> are untouched. Re-clone, or `git fetch --tags --force` and reset any local branch onto the new
> `main`. Release images and the Releases page are unaffected.

**Security — findings by Daybreak Blue**

* **Anonymous requests could fill the database with sessions.** Every web request that arrives
  without a usable session cookie stores a `sessions` row, whatever the route or status. Measured on
  a live server: 40 cookie-less `GET /login` wrote 40 rows, and the 10 that the guest-page throttle
  answered with 429 still wrote theirs, because `StartSession` runs before `ThrottleRequests`.
  Auth redirects, CSRF 419s and garbage cookies wrote rows too; only unknown paths did not. So the
  route throttles added in `ap.12` bounded page work, never database growth. A `ThrottleNewSessions`
  middleware now sits before `StartSession` and budgets session creation per address; over the
  budget the request is refused with the framework's 429 and nothing is stored. Growth is bounded at
  60 × `SESSION_LIFETIME` rows per address. Verified live: 70 cookie-less requests = 60 rows and 10
  refusals; 70 requests from a client holding its cookie = no new rows (#106)
* **Back navigation after logout.** The finding also claimed the API token sat in every page; that
  half was stale (hashed at rest and shown once since `ap.10`). The cache half stood: nothing had
  replaced the pageshow reload dropped with the Vue build. Authenticated responses now carry
  `Cache-Control: no-store` (#88)
* **Third-party assets without integrity.** The error pages loaded Bootstrap from jsDelivr with no
  `integrity` attribute; removed, the bundle already has it. The same check found the server page
  loading ApexCharts the same way — and the container CSP had been blocking it, so the charts were
  broken in the image without anyone noticing. ApexCharts is now an npm dependency built as its own
  Vite entry that only the server page loads, and a test fails on any view that references a script
  or stylesheet on another origin (#87)
* **Latest YABS run chosen by a caller-supplied timestamp.** The relation ordered by
  `output_date`, which comes from the benchmark payload; a run posted with a future time would pin
  itself as the result every view shows. Ordered by the server-side `created_at` now (#86)
* **Operator inventory in the repository.** `servers_import.csv`, 54 rows of hostname labels,
  providers, locations, specs and costs, had been committed in July and later deleted from the tree
  but not from history. Purged with `git filter-repo`; see the clone note above

**Fixes**

* **Prometheus offline-since missed brief recoveries in the coarse tiers.** A 15-minute
  `query_range` step evaluates `up` from the last sample within the lookback window, so a node that
  came back for two minutes between step points read as never up. Coarse tiers now query
  `max_over_time(up[step])`, folding every scrape in each bucket (#94, test fixed)
* **Address sort keys could be sorted as numbers.** DataTables type-detects a column from its sort
  values, and a packed IPv6 key can be all digits (`2001:4860:4860::8844` is one), so a column of
  such keys was compared as JavaScript numbers and 33-digit keys lost precision. Keys now start with
  a letter. The proposal's `other:` prefix sorted text above addresses; replaced with ordered
  letters that keep the fixed widths (#95)
* **Currencies: provider-derived list, and the stored one stays selectable.** Validation accepted
  only currencies on a hand-kept ISO table that already lagged real codes (XCG, ZWG); it now accepts
  any three-letter provider key with a usable rate (#100). And during a rate outage the edit form's
  currency list collapsed to USD, so the browser silently submitted USD for a EUR price on any
  unrelated edit; the stored currency stays in the list, and the edit fails on validation instead of
  relabelling the price (#98; #99 was the same fix filed twice)
* **Hide Domains and Hide Stats lost on DataTables page changes.** Both toggles only reached rows in
  the DOM, and DataTables keeps other pages' rows out of it. Both states now reapply on every draw,
  unconditionally: a first version guarded the calls and so reapplied "hide" but never "show",
  which Daybreak Blue caught in the follow-up (#102, #115)
* The 2022 `dashboard_currency` migration has a real `down()` (#111)

**Assessed and not changed** — closed on the pull requests with reasons: a multi-replica
registration lock (#92; every other cache is per-container), nodename corroboration that would break
hostname mapping for IP-targeted Prometheus instances (#93), two reports that inline `@section`
titles are unescaped (#96, #109; Blade escapes them, now pinned by a test, #114), a change that
would have disabled the boot-time migration guard (#97), backfills and key versioning for upgrades
that shipped months or years ago (#101, #103, #105, #108, #113), a "regression" that is upstream's
2022 API shape (#110), a null-location fix for a NOT NULL column (#112), and the cached-array
contract for providers and locations (#104).

**Dependencies**

* Laravel framework 13.31 → 13.33
* Front end: DataTables 3.0.4 → 3.1.1 (its new `exports` map made the bare stylesheet import
  resolve to JavaScript; imported by path now), sass 1.104 → 1.105, apexcharts 3.54 added and
  bundled; bundle rebuilt
* Dependabot: apexcharts majors are held until the charts have been checked in a browser (#107)

`composer audit` and `npm audit` report no advisories at these versions.

Test suite: **756 tests / 2,996 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.15` — September 2026

_A security release, plus one display fix. The security fixes come from the first batch of
findings filed against this repository by **Daybreak Blue**, OpenAI's Codex security program,
which proposed each one as a pull request.
Every proposal was verified against the code before merging — the two container findings were
reproduced in a throwaway container — and the record of what was taken, reworked or closed is
below. Dependency updates ride along._

> **Upgrading?** No schema change, so `AUTO_MIGRATE` has nothing to do and rolling back to `ap.14`
> is clean. Two behaviour changes are worth reading before pulling the image:
>
> * **php-fpm no longer listens on the container network.** It binds `127.0.0.1:9000`; the nginx
>   inside the container remains the only front. If anything outside the container spoke FastCGI
>   to port 9000 directly, that was never a supported setup and it stops working here.
> * **`/app/database` is now `root:www-data`, mode `1770`** (sticky, group-writable) instead of
>   www-data-owned. The entrypoint re-applies this on every boot, so existing SQLite bind mounts
>   need no action. The host-side recipe in the Docker notes changed accordingly; the old
>   `chown -R 82:82` still works until the container next starts and corrects it.

**Security — findings by Daybreak Blue**

* **Password-reset tokens sat in plain text in the `jobs` table.** The queued reset notification
  carries the live token as a property, and the `database` queue driver (what the image runs)
  serializes the whole notification into the `jobs` row — and into `failed_jobs` if delivery fails
  and stays there. Anyone with read access to the database could lift a token and reset the
  account. The notification now declares `ShouldBeEncrypted`, so the payload is encrypted with
  `APP_KEY` before it is stored. Jobs queued before the upgrade still process — the worker accepts
  both payload shapes. The regression test pushes a reset through the database queue and inspects
  the stored row rather than checking for the interface (#75)
* **The PHP identity could replace the migration source after all.** `ap.12` made
  `database/migrations`, `seeders` and `factories` root-owned so a compromised php-fpm worker could
  not stage code for the root-run `artisan migrate`. But www-data still owned the *parent*
  directory, and renaming a directory needs write permission on its parent only: `mv migrations
  migrations.old && mkdir migrations` succeeded as www-data in a test container, leaving root to
  execute whatever was put there on the next boot. `/app/database` is now root-owned with the
  sticky bit, which lets www-data create SQLite's journal and WAL files but refuses to let it
  rename or unlink entries it does not own. Verified: the rename now fails with `EPERM`; SQLite
  sidecar create/delete still works (#76). A second proposal for the same finding (#77) moved the
  SQLite file to a new default path under `database/sqlite/`; closed, because an existing install
  relying on the default path would have come up on an empty database
* **php-fpm inherited the base image's wildcard listener.** `php:*-fpm-alpine` ships
  `listen = 9000`, all interfaces, "for easy override" — and nothing overrode it, so FastCGI on
  port 9000 was reachable from every container on the same Docker network (and from the host, had
  the port been published). A direct FastCGI client bypasses every nginx rule, including the
  exact-match one that keeps uploaded files out of the interpreter. The pool now binds
  `127.0.0.1:9000`; confirmed with `php-fpm -tt` against the base image (#80; #78 was the same
  change filed twice)
* **Prometheus offline-since lookups fanned out per down target.** When nodes are offline, the
  status endpoint looked up when each was last seen up with up to four sequential range queries
  per target — bounded at 25 targets since `ap.12`, but still up to 100 requests per poll, with a
  slow Prometheus able to pin a PHP worker for 100 × the timeout, and browser timer ticks free to
  start a new poll while the previous one was still outstanding. The proposal here was reworked:
  Codex's single `max_over_time(timestamp(up == 1)[30d:15s])` subquery would have had Prometheus
  evaluate 172,800 steps per series on every 20-second poll. Instead the existing 1h/24h/7d/30d
  lookback tiers are kept but each tier is one range query over every still-unresolved instance
  (`instance=~"a|b|c"`, RE2-escaped), so a status request issues at most four Prometheus requests
  however many targets are down. The 25-target cap and its log line are gone, and the browser now
  skips a tick while a poll is in flight, as proposed (#79)
* **Documentation:** the yabs.sh examples spell out `https://` — `curl -sL yabs.sh | bash` lets a
  first plain-HTTP hop hand the script to whoever is on the path (#81)

**Fixes**

* **A server's specs disagreed across pages** (issue #74, reported by bugsse). The list and the
  edit form showed the values entered when the server was created; the detail page swapped in the
  latest YABS measurement for RAM and disk; and the create/edit forms still promised "YABS output
  will overwrite these values" — which the ingest stopped doing in `ap.1`, because `server_disks`
  is the disk source of truth and YABS only sees usable RAM and the root filesystem. The entered
  values now show everywhere. The measurements are not lost: they appear in the YABS Benchmark
  section as **Usable RAM** and **Root Filesystem**, and the form note now says what happens.
  No data change (#84)

**Dependencies**

* Laravel framework 13.30 → 13.31, Guzzle 8.1 → 8.2
* Front end: DataTables 3.0.3 → 3.0.4, sass 1.103 → 1.104, Vite 8.2 → 8.3; bundle rebuilt
* Release workflow: `docker/setup-buildx-action` 4.4.1, `docker/build-push-action` 7.4.0,
  `SonarSource/sonarqube-scan-action` 8.2.2, all SHA-pinned and verified against their tags; the
  dry-run build passed with them

`composer audit` and `npm audit` report no advisories at these versions.

**Tests**

* One flaky assertion fixed: the template-injection probe asserted the page contained no `42`,
  which a random CSRF token or row id occasionally did, failing CI on an unrelated bump. It now
  probes for a nine-digit product

Test suite: **739 tests / 2,443 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.14` — September 2026

_A dependency-only release. No application code, schema or configuration changes, so rolling back
to `ap.13` is clean. It exists because the framework and HTTP-client updates below only reach the
published image when a release is cut._

* **Guzzle 7.15 → 8.1.** A major bump, taken deliberately: the app's only contact with Guzzle is
  through Laravel's `Http` client with the `stream` and `allow_redirects` request options, both
  unchanged in 8.x, and nothing on Guzzle 8's removal list is referenced. Guzzle 8 also hardens
  cookie handling, proxy option validation and unserialization of persisted cookie jars
* **Laravel framework 13.22 → 13.30**, plus `laravel/sail` 1.64 → 1.67 and `mockery` 1.6.12 →
  1.6.15 (dev). Bug-fix releases; no security advisories in the range
* **Front end:** DataTables 3.0.0 → 3.0.3, axios 1.18 → 1.20 (upstream security hardening of
  runtime option handling), sass 1.102 → 1.103, Vite 8.1 → 8.2, laravel-vite-plugin 3.1 → 3.2.
  The committed bundle is rebuilt from these versions; the `assets` CI gate caught the one
  Dependabot PR that shipped the bump without the rebuild
* **Release workflow:** `docker/setup-buildx-action` 4.3.0, `docker/login-action` 4.6.0,
  `softprops/action-gh-release` 3.0.3, all SHA-pinned

`composer audit` and `npm audit` report no advisories at these versions. Test suite: **734 tests /
2,406 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.13` — July 2026

_A fast follow to `ap.12`, fixing one availability regression it introduced and one
account-enumeration path found while reproducing it. No database or configuration changes, so
rolling back to `ap.12` is clean — though `ap.12` is the release with the lockout._

* **Throttle buckets were not independent, and `ap.12` made that harmful.** An inline
  `throttle:n,1` does not get its own counter: Laravel keys a guest by `sha1(domain|ip)` and an
  authenticated caller by user id, with the *route absent from the key*. Every inline throttle on
  the site therefore shared ONE counter per identity, each route merely comparing that shared count
  against its own limit — so a high-limit route starved a low-limit one. Adding a 30/minute
  throttle to the guest GET pages in `ap.12` put ordinary page views into the same counter as the
  6/minute credential POSTs: **twelve login-page views were enough to make `POST /forgot-password`
  answer 429**, locking a user out of password reset. Every throttled route now uses a named
  limiter, whose `by()` key gives each bucket its own counter. The credential budget is unchanged —
  login, registration, reset request, reset submission, password confirmation and the verification
  resend still share one 6/minute budget, which is what the previous inline throttles added up to

* **A failed reset email revealed that the account exists.** Delivery is only *attempted* for an
  address that exists, so anything thrown out of it happens for real accounts and not for unknown
  ones: with an unreachable mail server `/forgot-password` answered **500** for a registered address
  and **302** for an unregistered one — a cleaner account-existence oracle than any timing
  difference. Reachable wherever delivery is inline, which is `QUEUE_CONNECTION=sync`: what
  `.env.example` ships, and therefore what the documented non-Docker production install inherits.
  The container's queue worker owns delivery, so this was never exposed there. The send is now
  wrapped so the response cannot depend on the outcome, and the failure is logged with its
  exception so a genuinely broken mail configuration stays diagnosable

Test suite: **734 tests / 2,406 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.12` — July 2026

_A security release covering three audit passes: 18, 15 and 3 findings respectively, including one
**high**. Everything reported was verified against the code before being fixed or rejected, and the
rejections are recorded below rather than left implicit._

> **Upgrading?** This revision **adds a migration** (the `jobs` and `failed_jobs` tables backing the
> new queue worker). `AUTO_MIGRATE=true` applies it on boot; without it the container refuses to
> start and says so. This is the first of these audit revisions to change the schema, so rolling
> back past it is not as clean as the previous ones.
>
> If you are coming from **`ap.9` or earlier**, note that `ap.10` carries the one breaking change in
> this series: API tokens are read from the `Authorization: Bearer` header only.

#### Second audit pass

_18 findings, 3 of them medium; 13 fixed, 5 assessed and deliberately left._

* **The account page now asks for your password before saving.** `AccountController::update()`
  can replace the account recovery email *and* mint a fresh API token, with no proof the caller
  knows the password — so a stolen session could convert itself into permanent access: move the
  email so password reset goes elsewhere, rotate a token so access survives a password change.
  Both now sit behind Laravel's `password.confirm`. Viewing the page is unchanged; saving prompts
  once, then returns you to the account page to submit again
* **`POST /confirm-password` was an unthrottled password oracle.** Every other credential-checking
  POST in `routes/auth.php` already carried `throttle:6,1`; this one, whose entire job is testing
  passwords, did not
* **nginx was logging live capabilities to container stdout.** The stock `combined` format logs the
  whole request line, so password-reset tokens (which sit in the path) and signed YABS URL
  signatures (which sit in the query) were landing in plaintext where any log shipper could read
  them. The access log now uses a format that drops the query string entirely and redacts the
  `/reset-password/…` and `/verify-email/…` path segments
* **The public server page ignored the Show YABS setting for two fields.** CPU frequency and the
  YABS-*measured* RAM rendered unconditionally, while the Geekbench and disk-speed cells directly
  beside them in the same template were correctly gated. Hiding YABS now falls back to the
  operator's own configured RAM figure rather than blanking the column
* **Exchange rates were used without checking they are usable.** `usdEquivalent()` divides by the
  rate, and only a `null` was rejected — so a provider returning `0` was a `DivisionByZeroError`,
  and a negative, non-numeric, `NAN` or `INF` rate silently wrote a corrupted `as_usd` that
  outlived the response causing it. Rates are cached for a week, so one bad response had a long
  tail. All unusable shapes now degrade to 1:1, loudly
* **Demo data is refused in production.** The demo set creates a verified administrator whose
  password is published in this README, so `SEED_DEMO_DATA=true` on a reachable deployment handed
  it to anyone who read the docs. Production now needs `ALLOW_DEMO_DATA_IN_PRODUCTION=true` as
  well — a public demo instance is legitimate, so this is a second switch rather than a block
* **`TrustHosts` trusted every subdomain of `APP_URL`.** Laravel's default is
  `^(.+\.)?example\.com$`, so anyone controlling any subdomain — a stale DNS entry, a takeover of
  an unused name — could send a `Host` header the app accepts, and password-reset mail is built
  from that host. Now pinned to the exact host, which is what this README already claimed
* **Bounds on request-driven external work.** An 8 MB ceiling on any single Prometheus response
  (a timeout bounds how *long* a reply takes, not how *big*); a 25-instance cap on the
  offline-since range-query fan-out, whose cost otherwise scaled with the number of *down* targets
  — exactly the number that spikes when the status page is most likely to be loaded; and a
  streaming size cap on the exchange-rate and IP-whois fetches, both of which run synchronously on
  a web request

#### Third audit pass

_A third pass found 15 more, including one **high** that the second pass's own fix introduced._

* **`TrustHosts` accepted any host with the configured one as a prefix.** The previous pass pinned
  the trusted host to the exact `APP_URL` hostname — but those patterns are **regular
  expressions**, which Symfony wraps as `{pattern}i` and matches **unanchored**. A bare
  `example.com` therefore accepted `example.com.attacker.invalid`, whose `Host` header then went
  into emailed password-reset links; it also accepted `evil.example.com` and `exampleXcom`, so the
  change had not even achieved the subdomain restriction it was made for. Now anchored and
  `preg_quote`d, matching what Laravel's own `allSubdomainsOfApplicationUrl()` does. The test that
  should have caught this applied the pattern with its own anchors added; it now applies it exactly
  as `Request::setTrustedHosts()` does
* **Reset tokens still reached the access log, via `Referer`.** The previous pass redacted them from
  the request line, but the reset page loads same-origin assets and
  `Referrer-Policy: strict-origin-when-cross-origin` sends the **full URL** for same-origin
  requests — so the token was written one line later, from the asset fetch. `Referer` is now
  redacted the same way, and the policy is tightened to `strict-origin` so browsers stop sending
  the path at all
* **Migration source was writable by the PHP identity while root executed it.** The image
  `chown -R`'d `/app/database` to `www-data` for SQLite's sake, which included
  `database/migrations`; the entrypoint then runs `artisan migrate` **as root**. A compromised
  worker could drop a migration and wait for the next boot. SQLite needs the directory and its own
  db file, not the shipped PHP, so the code directories stay root-owned
* **The whois/exchange-rate fetcher followed redirects.** Both target a fixed third-party endpoint,
  so following a redirect hands the destination to that third party — a `302` to `169.254.169.254`
  or an internal address makes it a blind SSRF from inside the app's network. Redirects are off
* **SMTP was never actually requiring TLS.** `config/mail.php` set `encryption`, which Laravel 13's
  SMTP transport does not read at all — it uses `scheme`, defaulting to opportunistic STARTTLS,
  which a network attacker can strip. Replaced with `MAIL_SCHEME` so `smtps` can be required
* **The public server page loaded every historical benchmark** for every public server although it
  renders only the newest, on an unauthenticated route that also had no rate limit. The eager load
  is capped to the latest run and the route is throttled — each request through the web group also
  persists a session row, so an anonymous caller could grow that table indefinitely
* **The password-reset form distinguished an unknown email from a bad token**, answering "does this
  account exist?" to anyone with a junk token. Both now render the same message. The reset
  notification is also queueable, so with a real queue configured the SMTP conversation leaves the
  request and the `/forgot-password` timing difference goes with it
* **Login throttling keyed accented spellings separately** from the account they resolve to under
  MySQL's accent-insensitive collation, doubling the allowance against one account per spelling
* **An ambiguous Prometheus hostname bound to whichever node answered first.** A stored short name
  like `web01` matches both `web01.dc1.example.com` and `web01.dc2.example.com`, and one machine's
  charts, filesystems and uptime rendered under the other's name with nothing on screen saying so.
  Ambiguity now resolves to nothing — "no monitoring data" is visible and correctable, confidently
  wrong data is not

#### Fourth audit pass

_Three findings, all in one area: what an unauthenticated caller can make the server do._

* **Guest pages persisted a session row per anonymous request.** Measured at one row per fresh
  cookie-less request with the shipped database driver — including for a 404 — so a caller that
  discards cookies grows the `sessions` table for as long as it keeps asking. Worth recording what
  this is *not*: the audit attributed it to the settings-snapshot middleware forcing a save, but
  disabling that middleware entirely changes nothing, and these pages cannot drop their session
  anyway because the login and reset forms need a CSRF token bound to one. It is Laravel's session
  handling, so the fix is a bound rather than a redesign: the four guest GET routes are now
  throttled like their POST counterparts already were, making growth at most rate ×
  `SESSION_LIFETIME`, which the session GC lottery prunes
* **SMTP had no application-level deadline.** `timeout` was `null`, so a stalled or tarpitting mail
  server held the PHP worker talking to it indefinitely — and with inline sending that worker was
  serving a public request. Now an explicit `MAIL_TIMEOUT`, defaulting to 10 seconds
* **The image now runs a queue worker, so password-reset mail leaves the request.** The previous
  pass made the reset notification queueable, but the shipped image set `QUEUE_CONNECTION=sync`,
  which sends inline — so it was a no-op exactly where it mattered. The image now uses the database
  queue with a supervised, unprivileged worker (recycled hourly, failures landing in `failed_jobs`
  rather than looping). Measured in the built image: the response for a known account and an
  unknown one are now 0.2210s and 0.2218s — indistinguishable, where the known-account branch
  previously carried the whole SMTP conversation

### Assessed and deliberately not fixed

* **Signed YABS runs have no per-capability quota** — the route already carries `throttle:4`,
  bounding this at roughly 2,880 rows across a 12-hour signature, and it needs a compromised
  monitored host to begin with
* **The API A-record lookup can block on DNS** — accurate, but `dns_get_record()` has no timeout
  knob; bounding it means a resolver library or another child process, which is disproportionate
* **Fresh bearer tokens pass through the unencrypted session table** — true, but that same row
  holds the session cookie's server-side state, which already grants full operator access
* **`export/all` materializes whole tables in memory** — unchanged assessment from the previous
  audit: authenticated, self-owned, small datasets; the worst case is 500ing your own request

* **Signed YABS runs still have no per-capability quota** (re-reported) — `throttle:4` bounds this
  to roughly 2,880 rows across a 12-hour signature, and it needs the signed URL to begin with
* **A fresh deployment lets the first requester claim the sole account** — this is the documented
  single-user bootstrap (`MAX_USERS`, registration closes once the cap is reached). A self-hosted
  app has nobody to authenticate its first user to
* **The YABS install pipes a remote script to a shell** — that is the upstream project's own
  documented workflow, not code this app ships or invokes

Test suite: **730 tests / 2,389 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.11` — July 2026

_A fast follow to `ap.10`, fixing one visual regression it introduced. No database or
configuration changes._

> **If you are upgrading from `ap.9` or earlier, read the `ap.10` notes below first.** That
> release contains the one breaking change in this series: **API tokens are now read from the
> `Authorization: Bearer` header only** — `?api_token=`, a request-body field and the basic-auth
> password are no longer accepted. Existing tokens keep working; only the transport moves.

* **Sort arrows sat on the left of some column headers and the right of others.** DataTables
  styles a column by the type it *detects*: a column it reads as numeric or date gets
  `flex-direction: row-reverse` on its header, which moves the sort arrow to the left of the
  title. Nothing declares that per column — it follows from the cell contents, so giving the
  numeric columns proper sort keys in `ap.10` is what made the detection start firing. Exactly
  the columns fixed there moved their arrows, and the rest did not. The same detection also
  right-aligned the Price column, header and body cells, on servers, shared, reseller,
  seedboxes, domains and misc — the other numeric columns were shielded by Bootstrap's
  `.text-center`, whose `!important` blocked it, while Price carries only `.text-nowrap`. Both
  pieces of type-based styling are now switched off: only the *ordering* behaviour is wanted
  from type detection, not its opinion about layout, and alignment stays with the per-column
  classes the views already set. 148 sortable headers now carry the arrow on the right, none on
  the left

Test suite: **658 tests / 2,246 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.10` — July 2026

_A security release, from a full-repository audit, plus a table-sorting fix. Two audit
findings accounted for 65 of the 70 reported issues, and both had a single root cause each.
One breaking change: API tokens are now read from the `Authorization` header only._

* **Vue is gone, and with it a client-side template injection on every index page.** The app
  shipped `vue.esm-bundler.js` — the Vue build that includes the browser template compiler —
  and mounted it on each page's whole `#app` container. Vue therefore treated the
  server-rendered markup as a template, and Blade's escaping does nothing to `{{ }}`: any
  stored value containing a mustache became an expression the runtime compiled and executed.
  A provider name of `{{ $options.constructor.constructor('…')() }}` ran arbitrary JavaScript
  in the app's origin. Reachable without a second account through two paths — the `org`,
  `isp`, `city` and `asn` fields returned by ipwhois.app, and the `cpu_model` a YABS run
  reports from the monitored box. Vue's entire job here was a delete-confirmation dialog, two
  `<select>`s that recompute a link, and a DNS autofill button; all four are now plain
  listeners with event delegation, so no template compiler is shipped at all. The bundle drops
  from 506 KB to 330 KB, and the CSP no longer needs `'unsafe-eval'`
* **The query API declared its JSON responses as `text/html`.** Twenty-six endpoints
  serialized to a JSON string and handed it to the generic `response()` helper, which sets no
  content type — so Symfony labelled them `text/html; charset=UTF-8` and a browser parsed
  stored `<img onerror=…>` as an active element. `nosniff` does not help when the server is
  actively declaring HTML. All of them now send `application/json; charset=UTF-8`
* **API tokens are accepted only in the `Authorization` header.** Laravel's built-in `token`
  driver also honours `?api_token=`, a request-body field and the basic-auth password, and
  none of that is configurable — so the app now registers its own guard. A credential in a URL
  leaks into access logs, `Referer` headers and browser history, and it was what let a plain
  browser navigation authenticate an API route in the first place. The documented interface
  has always been `Authorization: Bearer`, so scripts that follow the README are unaffected
* **`/api/online/{hostname}` had no process bound and no dedicated rate limit.** It inherited
  only the generic 60/min API bucket, six times its web sibling's allowance, and `ping`'s
  `-W` option bounds the wait for a reply — not name resolution, and not a child that never
  exits. It now runs through `Symfony\Component\Process` with a 5-second wall-clock timeout
  (an argument array, so no shell is spawned) and carries the same `throttle:10,1` as the web
  route
* **Index tables sorted formatted numbers as text.** DataTables orders on a cell's text
  unless the cell supplies a sort key, so YABS Geekbench scores ordered `1000, 300, 90`;
  `512MB` sorted above `32GB` and `2TB` between `22GB` and `500GB`; and a price column
  compared `107.88 USD p/y` against `50 USD p/m` digit by digit. Nine columns were affected
  across YABS, shared, reseller, seedboxes, domains and misc — `/servers` already had sort
  keys, and extending that same mechanism is the fix. Every key comes from a normalised
  column the schema already carries (`ram_mb`, `disk_gb`, `disk_as_gb`, `*_as_mbps`,
  `usd_per_month`), so display and ordering cannot drift apart. Note that Price therefore
  sorts by monthly USD, comparable across currencies and billing terms, rather than by the
  raw amount shown. The Geekbench key follows whichever score is displayed, since the cell
  shows the v5 run when there is one and the v6 run otherwise
* **IP addresses sorted as text**, putting `45.77.120.80` after `205.185.120.45`. The IP and
  DNS address columns now order by address: `Process::addressSortKey()` packs the address
  with `inet_pton`, whose fixed-width hex sorts lexicographically in exactly numeric order,
  and groups IPv4 before IPv6 before the hostnames and MX values the DNS column also holds
* **`TRUSTED_PROXIES='*'` is no longer the documented default.** `*` tells Laravel to believe
  the `X-Forwarded-*` headers on every request, so anything able to reach the container
  directly picks the client IP it logs and throttles by. The README and `.env.example` now
  ask for the proxy's actual IP or CIDR and explain the consequence

### Breaking changes for forks

* `config/auth.php` now points the `api` guard at the app's own `api-token` driver, registered
  in `AuthServiceProvider::boot()`. A fork that relied on `?api_token=` must move the token
  into the `Authorization` header
* `resources/views/components/modal-delete-script.blade.php` is deleted. The delete dialog now
  takes its resource segment as a prop — `<x-delete-confirm-modal uri="servers" />` — and its
  triggers are `.btn-delete[data-id][data-title]` rather than `@click="confirmDeleteModal"`
* `vue` is no longer a dependency, and `globalThis.Vue` is not defined

Test suite: **656 tests / 2,239 assertions**, green on both SQLite and MySQL, plus two
headless-Chromium passes: 20 checks over the rewritten interactions under the tightened CSP,
and a sweep that clicks every sortable column on every index page and verifies the resulting
order against each column's real numeric meaning (52 numeric columns, all correct).

## Fork revision `ap.9` — July 2026

_Adds a fourth theme and fixes three long-standing CSS/JS defects found while building it. No
database or configuration changes, and nothing here affects forks._

* **New theme: Modern (Dark).** Select it under Settings → Appearance. Near-black panels on a
  `#0d0e12` page, 1px borders in place of shadows, a `#5b9cf8` accent, and IBM Plex Sans paired
  with IBM Plex Mono for anything read as data — hostnames, prices, sizes, ids and badges. The
  fonts are self-hosted from the npm packages and copied to `/webfonts` at build time, so there
  are no external requests; the other three themes never fetch them, since a webfont is only
  downloaded once a rule asks for it. Adding the theme changes nothing for the existing three,
  verified by diffing the built stylesheet rule by rule
* **Prometheus charts rendered in light colours on every dark theme.** The chart code detected
  dark mode by looking for a stylesheet whose URL contained "dark" — a test that stopped
  matching anything in `ap.7`, when the three per-theme stylesheets were consolidated into one
  hashed asset. It now reads the theme from the `<html>` element
* **Table headers had no background on the index tables.** DataTables ships a rule at the same
  CSS specificity as the app's own header rule and loads after it, so it won the tie and painted
  header cells transparent. The app's rule is now specific enough to survive it
* **Every theme was rendering another theme's `<select>` colours.** Five per-theme rules were
  written `[data-theme="X"] .form-control, .form-select` — a comma starts a new selector, so the
  `.form-select` half carried no theme scope at all and applied everywhere, with the last one in
  the file winning globally. Most visibly, focusing a dropdown on the **light** theme painted
  its text near-white on white. Each theme now keeps its own values. The neutral dark theme is
  byte-for-byte unaffected; the default dark theme picks up the one colour it always declared
  for itself

Test suite: **630 tests / 2,031 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.8` — July 2026

_A dark-theme polish release. No behaviour, database or configuration changes, and nothing
here affects forks._

* **Dropdown menus and the delete-confirmation dialog were white on both dark themes.** Both
  computed `#ffffff` against a `#141414` page. The `bootstrap-dark-5` package retired in `ap.7`
  had left Bootstrap's own values at their light defaults and relied on this app's stylesheet
  to do the theming, so any component the stylesheet did not cover stayed light. Bootstrap is
  now switched into its native dark mode (`data-bs-theme`) for the two dark themes, which also
  makes select chevrons legible and the file input's button dark instead of light. The light
  theme is untouched
* **DataTables' sort arrows keep their per-theme colours.** Enabling Bootstrap's dark mode let
  DataTables apply its own palette, which uses one colour for both states and lost the
  distinction between the sorted column and the rest
* **Table pagination is sized like the rest of the table chrome.** Bootstrap renders page links
  at its default size while every other control around the table is small — 38px tall against
  28-31px for the buttons, search box and length selector — which made the row beneath the table
  half again as tall as the one above it. Page links now match the control buttons exactly

Test suite: **630 tests / 2,031 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.7` — July 2026

_The toolchain release. The front end moves off an end-of-life build system, five major
front-end dependencies are upgraded, the three theme stylesheets collapse into one, and the
project's canonical home moves to GitHub. **If you have forked this repo, read the breaking
changes below before merging** — the build commands and the built asset paths have changed._

**Build system: laravel-mix → Vite**

* laravel-mix 6 was its final release and pinned `webpack-dev-server ^4`, which was the sole
  cause of eight unfixable dependency advisories. Removing it removed all of them; the project
  now reports zero known vulnerabilities from both `npm audit` and `composer audit`
* Builds drop from roughly 28s to 4s. `npm run build` replaces `npm run production`, which is
  kept as an alias; `npm run dev` replaces `watch`/`hot`
* Assets are emitted to `public/build/` with content-hashed filenames and resolved through a
  committed manifest by Laravel's `@vite` directive, so a deploy can no longer serve a stale
  stylesheet from a browser cache. Built assets remain committed and the Docker image still runs
  no npm step
* A latent collision is resolved: `resources/css/app.css` and `resources/sass/app.scss` were both
  written to `public/css/app.css` and silently merged by mix

**One stylesheet for all three themes**

* `light.css`, `dark.css` and `neutral-dark.css` were near-duplicates — dark and neutral-dark had
  an identical selector sequence and 126 selectors were common to all three. They are now a single
  `resources/css/theme.css` where every value that differed between themes is a custom property,
  selected by `data-theme` on `<html>`. About 1,500 lines of duplicated CSS are gone
* The `bootstrap-dark-5` package is dropped. It bundled an **older Bootstrap**, so the dark themes
  were rendering on a different Bootstrap version than the light one; all three now share 5.3.8
* Verified against a pre-change baseline in a real browser: 228 computed-colour samples across
  three themes and five pages, all identical. Theme appearance is unchanged

**Front-end major upgrades** — each landed as its own reviewable change, gated by a new CI job

* FontAwesome 6 → 7, Vue 2 → 3, jQuery 3 → 4, DataTables 1 → 3, sass-loader 12 → 17
* The legacy `datatables` 1.10 package (unmaintained since 2018, loaded redundantly alongside
  `datatables.net-bs5`) is removed

**Fixes found along the way**

* **`PDO::MYSQL_ATTR_SSL_CA` is deprecated in PHP 8.5** — `config/database.php` now uses
  `Pdo\Mysql::ATTR_SSL_CA`. Same constant, and the class exists from 8.4, so nothing changes for
  8.4 installs
* **FontAwesome's font path was configured three ways wrong** — set after the imports, using the
  v6 variable name, and v7 had moved to the Sass module system. It only ever worked because the
  stylesheet happened to be emitted next to the fonts
* **Sort arrows were invisible in both dark themes** — DataTables 3 draws them with CSS borders
  coloured by custom properties and picks its dark palette from `:root.dark`, which this app never
  sets. Each theme now supplies the arrow colours
* **An 8px gap sat above every table** — DataTables 3 applies Bootstrap's `.mt-2` utility to its
  layout rows, and that utility is `!important`, so the stylesheet's existing `margin: 0` never
  applied. This is what made header text look bottom-heavy
* **Table header text is vertically centred** — header cells never set `vertical-align`, so they
  inherited Bootstrap's `bottom`
* **Price/yr derives from `as_usd`** rather than the rounded monthly figure, fixing a rounding
  drift on annual terms

**Project infrastructure** (no effect on running the app)

* GitHub is now the canonical repository; CI, SonarQube Cloud analysis and Dependabot run on
  GitHub Actions
* CI gained an `assets` job that runs a real production build, and a staleness gate that rebuilds
  and diffs against the committed output — because a green PHP test run says nothing about whether
  the front end still compiles, which is exactly how five breaking major bumps landed at once
* Dependabot is configured so major bumps arrive one PR at a time rather than grouped

### Breaking changes for forks

Nothing here changes the app's behaviour or its database. These matter only if you have modified
the front end or build tooling.

| If you changed… | What to do |
|---|---|
| `webpack.mix.js` | Deleted. Port your build steps to `vite.config.js` |
| `resources/css/light.css` / `dark.css` / `neutral-dark.css` | Deleted. Port customisations to `resources/css/theme.css`, whose per-theme values are custom properties under `:root`, `[data-theme="dark"]` and `[data-theme="neutral-dark"]` |
| Anything linking `public/css/app.css`, `public/css/theme.css` or `public/js/app.js` | Those paths no longer exist. Assets are hashed under `public/build/` and emitted by `@vite(['resources/js/app.js'])` in the layouts |
| Custom CSS targeting DataTables | DataTables 2 renamed every wrapper class: `.dataTables_wrapper` → `.dt-container`, `_filter` → `.dt-search`, `_length` → `.dt-length`, `_info` → `.dt-info`, `_paginate` → `.dt-paging`, `.paginate_button` → `.dt-paging-button`, and the pagination control is now a `<button>`, not an `<a>` |
| Blade templates using Vue | Vue 3: `new Vue({el, data: {...}})` becomes `Vue.createApp({data() { return {...} }}).mount('#app')`, and `data` must be a function |
| `resources/js/app.js` | Now an ES module. Note that `import` statements are hoisted, so anything relying on a global (jQuery) must import `./jquery-global.js` first rather than assigning inline |
| `resources/sass/_variables.scss` | Deleted. FontAwesome is configured with `@use "..." with ($font-path: "/webfonts")` |
| `bootstrap-dark-5` | Removed as a dependency |
| A custom Dockerfile | The base image is now `php:8.5-fpm-alpine`. `composer.json` still allows `^8.4`, so 8.4 remains supported for non-Docker installs |

Test suite: **630 tests / 2,031 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.6` — July 2026

_A small quality-of-life release for the navigation bar._

* **The "More" dropdown is gone** — all sixteen sections are now top-level links, grouped by
  kind (services, then DNS/IPs, catalogs, YABS, labels/notes/misc), with Settings and Account
  moved to the right beside Log Out. Below 1200px the bar collapses to the standard hamburger,
  which stacks every link — nothing is hidden behind a second-level menu at any width
* **The navbar spans the full viewport** (`container-fluid`) so the flattened row fits at common
  laptop widths — verified against rendered screenshots at 1200/1280/1366px, including with a
  long custom `APP_NAME` (which now wraps gracefully instead of clipping off-screen)
* **Active-state highlighting follows you into subpages** — section links match their whole
  route namespace, so "Servers" stays lit on server show/edit/create/compare pages instead of
  only the index. Two internal route names (`servers.public`, `servers.compare-choose`) were
  renamed into the `servers.*` namespace; URLs are unchanged

Test suite: **620 tests / 2,017 assertions**, green on both SQLite and MySQL.

## Fork revision `ap.5` — July 2026

_The referential-integrity release: the database is now authoritative for every relation the
application previously guarded only with raceable check-then-write code. Fifteen foreign keys,
each proven live on legacy-shaped databases with dangling data, on both drivers._

**Catalog foreign keys**

* **Ten restrictive FKs from the service tables to the catalogs** — servers (os/provider/
  location), shared and reseller hosting, seedboxes (provider/location), and domains (provider).
  A service created between a catalog delete's in-use check and the delete itself can no longer
  leave a dangling reference: the delete is refused at the database layer and surfaced as the
  existing friendly "assigned to services" error
* **`settings.default_server_os` is constrained too** — an OS used solely as the configured
  default can no longer be deleted out from under the server-create form (and a null default now
  preselects nothing, instead of whichever OS happens to carry id 1)
* **DNS service links carry `ON DELETE SET NULL`** — deleting a linked server, shared/reseller
  account or domain now detaches its DNS records in the same statement, instead of leaving a
  dangling id rendered as a dead link on the DNS detail page

**Migration notes — please read before upgrading**

* The catalog reference columns become **nullable** and lose their legacy magic defaults
  (`9999`, and `0`/`20` for the OS columns) — those sentinels were dangling references by
  construction. Any existing dangling reference (including the sentinels) is reconciled to
  `NULL` with a warning in the log; the UI renders these as `-`, exactly as it already did
* Notable under the hood: Laravel 13 adds **enforced** foreign keys on SQLite via a full table
  rebuild, so both drivers get identical integrity — there is no SQLite second-class mode
* These migrations cannot be rolled back on SQLite (the driver cannot drop foreign keys);
  they reverse cleanly on MySQL. **Back up before upgrading**, as with any schema change
* The demo seeders no longer assume fixed auto-increment ids — demo catalog references now
  resolve positionally, producing identical data on fresh installs and valid references anywhere

Test suite: **616 tests / 2,009 assertions**, green on both SQLite and MySQL.
Every constraint is pinned by schema and behavioral regression tests, including the
delete-race path and the legacy-reconciliation shape.

## Fork revision `ap.4` — July 2026

_Full web/API parity for servers, persistent per-user table customization, and the deepest
hardening pass yet: the adversarial review loop ran a further 43 rounds until it sealed at two
consecutive clean audits, alongside three cross-model review rounds and two Sonar batches —
every fix pinned by a regression test, mutation-tested, and back-tested against its parent
commit._

**Features**

* **Full REST API / web-form parity for servers** — labels and IP assignments can now be created
  and updated through the API exactly as through the forms; partial PUTs touch only the submitted
  fields, applied atomically with the same locked-read discipline as the web paths
* **Persistent table customization** — column sorting persists, and a new **Columns** menu
  shows/hides columns per table; both are stored per user in the database (new `user_preferences`
  table), so they follow you across browsers and survive redeploys
* **Standardized `Price/yr` column** — every service table can show a normalized
  price-per-year in USD alongside the native billing term
* **Database-backed sessions** — logins survive container redeploys instead of living in
  ephemeral files

**Security & data-integrity hardening**

* **Registration cap race closed** — `MAX_USERS` enforcement serializes on an atomic lock with an
  authoritative re-check inside the transaction: two concurrent sign-ups can no longer both land
  under a cap of 1, and the cap no longer depends on a cacheable settings row existing
* **The duplicate-race 500 class eliminated app-wide** — seven unique-validated write paths
  (registration, account email, the four catalog stores, note re-pointing) turned a lost
  concurrent-duplicate race into a raw database 500; all now return the normal validation error
  through one shared helper
* **Derived-column overflow rejected at validation** — a price whose USD conversion exceeded the
  column (any stronger-than-USD currency) was a MySQL 500 mid-transaction and silent corruption
  on SQLite; USD derivations are now bounds-checked on every pipeline (web, API including partial
  PUTs, import) and rounded identically on both drivers
* **Web date rules hardened to `Y-m-d`** — the bare `date` rule accepted any parseable string
  ("May 2030"), a MySQL 500 and a persistent SQLite dashboard crash once the row came due; the
  web rules now match the API's
* **YABS webhook hardened** — bodies bounded at 64 KB with strict nested validation and array
  caps; replayed deliveries (the signed URL is valid for 12 h) are idempotent, enforced by a new
  unique run index with a legacy-deduplicating migration; interrupted runs with partial fio
  output ingest instead of 500ing; and a rolled-back ingest can no longer report success
* **Atomicity and correctness sweep** — DNS creation is transactional like every other multi-row
  create; favicon replacement survives failure on either side of the filesystem/DB boundary;
  label-assignment errors no longer masquerade as duplicate suppressions; WHOIS enrichment has
  strict timeouts and tolerates sparse responses; `default_server_os` must reference a real OS
* **Browser-security headers in the container** — `X-Content-Type-Options`, `X-Frame-Options`,
  `Referrer-Policy` and a Content-Security-Policy audited against the app's actual asset origins
  (self-hosted only, no foreign script origins, `object-src 'none'`)

Test suite: **607 tests / 1,974 assertions**, green on both SQLite and MySQL.
`composer audit` and `npm audit` pass clean.

## Fork revision `ap.3` — July 2026

_Patch release for an `ap.2` container regression._

* **SQLite deployments broke under the new php-fpm stack**: PHP now runs as `www-data`
  instead of root, and `/app/database` wasn't writable by it — any save failed with
  "attempt to write a readonly database" (reads worked). The image now grants ownership,
  and bind-mounted database directories need `chown -R 82:82` on the host (see the
  Docker notes). MySQL deployments were unaffected.

## Fork revision `ap.2` — July 2026

_A full-codebase simplification and dead-code pass, another multi-round security review, and a
production-grade container — all independently reviewed (multi-agent + cross-model) with every
fix pinned by a regression test._

**Simplification & dead-code removal** (~2,800 net lines gone)

* Table-driven export layer: one section registry drives the seven per-type exports, the combined
  JSON export and the CSV ZIP; shared pricing/relation transform helpers
* Shared model traits for the session sort scope and pricing sort (was five copied `boot()`s and
  nine copied sort blocks); controllers share validation rules, cache fan-out helpers and the
  pricing/labels update tail
* Shared blade partials for the home-page tables, the DataTables init (14 index pages) and the
  server-list Prometheus/status script (both index variants, one parameterized partial)
* Removed ~45 dead files: legacy laravel/ui auth controllers (and the `laravel/ui` package),
  32 orphaned blade components, empty controllers, unused factories, dead config/scripts, and
  unused composer/npm dependencies
* Drift guard: every CSV header list is asserted per-section against its transform's actual output

**Performance**

* Dashboard summary is one aggregate query (was five full-table fetches summed in PHP)
* Prometheus offline-host resolution batched into a single query, shared by the list and detail
  pages (was one HTTP round-trip per offline node on each)
* Fixed O(n²) CSV header collection; pricing totals via SQL subqueries; dropdown pages fetch only
  the columns they render; halved currency-rate cache reads

**Security & data integrity**

* `make:database` validates identifiers against an allowlist instead of interpolating raw
  input/config into `CREATE DATABASE`
* Every write path — store, update **and destroy** for all service types — now runs in a single
  DB transaction: no partial updates and no orphaned child rows on failure
* The signed YABS API answers malformed payloads with 422 (500 only for genuine server failures);
  API note misses use the JSON 404 contract; the password-reset form no longer reveals whether an
  account exists
* `.dockerignore` keeps `.env`, VCS internals and local artifacts out of image builds;
  `APP_KEY` is now **required** at container start (fail fast — previously a redeploy without a
  persisted volume silently rotated the key, invalidating sessions and signed URLs)
* Production install docs: `--no-dev` (no Ignition/dev tooling), cached config/routes/views, a
  real web server rooted at `public/`, and `SESSION_SECURE_COOKIE` guidance for HTTPS

**Docker: nginx + php-fpm**

* The container serves via nginx + php-fpm under supervisord, replacing `php artisan serve`
  (PHP's single-threaded dev server) — same port 8000, same env vars otherwise
* Healthcheck hits a real HTTP endpoint with the correct `Host` header (the old probe was
  rejected by TrustHosts); container logs now show real client addresses via nginx

Test suite: **498 tests / 1,528 assertions**, run against both SQLite and MySQL.
`composer validate --strict`, `composer audit` and `npm audit` all pass clean.

> **Breaking change for Docker users:** the `APP_KEY` environment variable is now required —
> see [Run using Docker](README.md#run-using-docker).

## Fork revision `ap.1` — July 2026

_This fork's first dedicated release, built on the `4.1.0` baseline below._

**Framework upgrade — Laravel 11 → 13**

* Upgraded Laravel `11.48` → `12.62` → `13.18` (staged, one major at a time), on PHP 8.4
* Upgraded PHPUnit `11` → `12`, Tinker `2` → `3`; refreshed all Composer dependencies
* Renamed the CSRF middleware `VerifyCsrfToken` → `PreventRequestForgery` (Laravel 13 rename;
  adds `Sec-Fetch-Site` origin verification on top of token checking)
* Removed the unused `yajra/laravel-datatables-oracle` package — DataTables is used client-side
  only, so it was server-side dead weight (and the sole dependency forcing a major bump each hop)
* Verified across the whole upgrade: full test suite green on both SQLite and MySQL,
  `config:cache`/`route:cache`/`view:cache`, migrations from zero, and a real file-cache
  round-trip of eager-loaded model collections (the production cache path the test suite,
  which uses the array driver, can't otherwise exercise)

**Security & data-integrity hardening**

An extensive multi-pass review (internal + cross-model) hardened every write path. Highlights:

* **Input validation parity across web forms, the REST API, and CSV import** — closed-set fields
  (server/payment terms, RAM/disk units, booleans) constrained to their real domains; a
  convertible-currency allow-list (unknown or unrated currencies are rejected rather than
  silently converted 1:1 as USD); price and capacity fields bounded to mirror the forms and
  column limits. The three surfaces now share one set of rule definitions
* **CSV import made strict** — every column is parsed from its raw string *before* casting and
  validated against the same invariants the UI enforces; a rejected row is reported and creates
  nothing (no orphaned provider/location/OS catalog rows), all inside a per-row transaction
* **XSS / request-safety fixes** — the shared delete-confirmation modal no longer renders a
  service name via `v-html` (stored-XSS vector) and its "No" button no longer submits the delete
  form; Prometheus-sourced labels are rendered via `textContent`, and the ping tool rejects
  option-style hostnames
* **MySQL-vs-SQLite correctness** — production runs MySQL, so the test suite now runs against
  both engines in CI; this surfaced and fixed a class of bugs invisible under SQLite
  (string-vs-int columns, changed-vs-matched row counts, strict-mode truncation/overflow)
* **Cache-invalidation, null-safety and API-consistency fixes** throughout — stale caches after
  edits, 500s on missing/legacy-orphan records, and catalog endpoints returning `200 []` for
  missing IDs are all resolved
* **Modern `yabs.sh` compatibility** — Geekbench 6-only runs, auto-skipped fio/iperf blocks,
  numeric uptime, and 128+ thread machines all ingest and display correctly

---

# Baseline changelog (`4.1.0`, shared with upstream cp6/my-idlers)

_The history below is the `4.1.0` baseline the fork's `+ap` revisions build on._

## 4.1.0 changes (February 2026):

* Added data export feature for all service types (servers, domains, shared, reseller, seedboxes, DNS, misc)
* Export data in JSON or CSV format
* Added export buttons to all index pages
* Added global export section to settings page for exporting all data at once
* Global CSV export creates a ZIP file with separate CSV files per service type
* Added new API endpoints for data export:
  - `GET /api/export/servers?format=json|csv`
  - `GET /api/export/domains?format=json|csv`
  - `GET /api/export/shared?format=json|csv`
  - `GET /api/export/reseller?format=json|csv`
  - `GET /api/export/seedboxes?format=json|csv`
  - `GET /api/export/dns?format=json|csv`
  - `GET /api/export/misc?format=json|csv`
  - `GET /api/export/all?format=json|csv`
* Added ExportService for centralized export logic
* Added comprehensive test suite for export functionality
* Modernized confirm-password and verify-email auth pages
* Redesigned error pages (401, 403, 404, 500, 503) with card layout and light/dark mode support

## 4.0.0 changes (February 2026):

* Updated Laravel version to 11.48
* Updated Bootstrap version to 5.3.8
* Updated all composer package versions
* Updated all npm package versions
* Fixed security vulnerabilities in dependencies
* Added comprehensive seeders for Users, Servers, Shared, Reseller, Domains, Misc and DNS
* Added YABS seeder with sample benchmark data
* Updated Dockerfile to PHP 8.4 with additional extensions (bcmath, pcntl)
* Improved Dockerfile with production optimizations and health check
* Improved run.sh with better env defaults, caching and optional auto-migrate
* Modernized auth pages (login, register, forgot/reset password) with clean design
* Added light and dark mode support for auth pages
* Added `MAX_USERS` env variable to control registration limit (0 = unlimited)
* Redesigned dashboard with cleaner stat cards, costs and resources sections
* Modernized navbar with improved styling and hover states
* Updated dark mode with new color scheme and page background
* Modernized all index pages with consistent card-based layout and improved table styling
* Improved DataTables styling (search, pagination, dropdown) for light and dark modes
* Fixed DataTables error alerts on empty tables
* Made demo user and sample data seeding optional via `SEED_DEMO_DATA` env variable
* Redesigned all create and edit pages with organized card sections and consistent form styling
* Redesigned all show/detail pages with polished detail cards and visual hierarchy
* Modernized settings page with organized card-based sections
* Modernized account page with profile and API token sections
* Modernized server and YABS comparison pages with improved table styling
* Modernized public server listing page with consistent design
* Added comprehensive test suite with 150 tests covering all major features
* Added servers index card view option in settings (table or cards layout)
* Fixed Vue.js loading issues on comparison pages
* Fixed server comparison null value handling
* Fixed inactive services still being counted in cost calculations and "Due Soon" ([#125](https://github.com/cp6/my-idlers/issues/125), [#112](https://github.com/cp6/my-idlers/issues/112))
* Fixed OS icons showing wrong icons for certain OS IDs ([#123](https://github.com/cp6/my-idlers/pull/123))
* Removed unused legacy auth pages and components

### Test Suite

The application includes a comprehensive test suite — 620 tests / 2,017 assertions as of ap.6 —
run against **both SQLite and MySQL** (production is MySQL, and several bug classes are invisible
under SQLite). Every hardening fix is pinned by a dedicated regression test.

**Feature Tests:**
- Authentication (login, registration, password reset, email verification)
- Servers CRUD operations and validation
- Domains CRUD operations and validation
- DNS records CRUD operations and validation
- Providers, Locations, Labels, OS CRUD operations
- IP addresses CRUD operations with HTTP mocking
- Home dashboard functionality

**Unit Tests:**
- Server model (server types, comparison logic)
- Pricing model (cost calculations, term conversions)
- Settings model (sorting/ordering logic)
- Labels model (assignment operations)
- IPs model (IPv4/IPv6 handling)
- DNS model (type constants)

Run tests with:
```shell
vendor/bin/phpunit
# or with testdox output
vendor/bin/phpunit --testdox
```

### Database Seeding

The seeder is split into two parts:

**Core data (always seeded):** Settings, Providers, Locations, OS, Labels - required for the app to function.

**Demo data (optional):** Admin user and sample services (servers, domains, shared hosting, etc.)

```shell
# Fresh install (core data only - recommended for production)
php artisan migrate:fresh --seed

# Fresh install with demo data
# First add SEED_DEMO_DATA=true to your .env file, then:
php artisan migrate:fresh --seed
```

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SEED_DEMO_DATA` | `false` | Set to `true` to seed demo user and sample data during `migrate:fresh --seed` |
| `ALLOW_DEMO_DATA_IN_PRODUCTION` | `false` | Required **in addition** to `SEED_DEMO_DATA` when `APP_ENV=production`. The demo set creates a verified administrator with the password documented below, so seeding it on a reachable deployment hands that deployment to anyone who reads this file. Only set it if you are deliberately running a public demo |
| `MAX_USERS` | `1` | Registration closes once this many users exist. `0` = unlimited — every account has full access to all stored data, so only raise this deliberately |

### Demo Login Credentials

When `SEED_DEMO_DATA=true` is set, a demo user is created:

| Email | Password |
|-------|----------|
| admin@admin.com | password |

#### Please run the following if updating from an existing install:

```shell
composer update
php artisan migrate
php artisan route:cache
php artisan cache:clear
```
