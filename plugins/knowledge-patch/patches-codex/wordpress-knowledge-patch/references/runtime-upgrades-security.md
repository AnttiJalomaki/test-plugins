# Runtime, upgrades, and security

Version and batch attributions are attached to the guidance they qualify.

## Runtime requirements and error handling

### PHP hash extension requirement

*Attribution: 6.8-guide.*

WordPress 6.8 requires the PHP `hash` extension and checks for it during installation and upgrades.

### PHP 7.4 minimum

*Attribution: 7.0-guide.*

WordPress 7.0 requires PHP 7.4 or newer. Upgrade servers running PHP 7.2 or 7.3 before updating WordPress.

### PHP 8.5 compatibility in 6.9

*Attribution: core-field-guides.*

WordPress 6.9 adds beta support for PHP 8.5 and retains a PHP 7.2 minimum.

### PHP 8.6 compatibility in 7.2 Beta 5

*Attribution: 2026-11-wordpress-release-notes.*

WordPress 7.2 Beta 5 resolves all known PHP 8.6 compatibility issues in core. Verify plugin and theme compatibility before upgrading PHP. [WordPress 7.2 Beta 5 release](https://wordpress.org/news/2026/11/wordpress-7-2-beta-5/)

### Minimum MySQL version in 6.5

*Attribution: core-field-guides.*

WordPress 6.5 raises its MySQL minimum from 5.0 to 5.5.5. Upgrade older database servers before installing this release.

### Error exceptions and hooks

**Fatal errors raised through `wp_trigger_error()` in 6.7 (core-field-guides).**

When the error level is `E_USER_ERROR`, `wp_trigger_error()` now throws `WP_Exception`. Code that intercepts fatal errors from this function must handle an exception on the path where WordPress emits the error.

**Error hooks with debugging disabled (7.0-guide).**

Callbacks hooked into `wp_trigger_error()` can now run when `WP_DEBUG` is disabled.

### OPcache in Site Health

*Attribution: 7.0-guide.*

Check Site Health > Info > Server for OPcache information.

### Memory limit for WP-Cron in 6.3

*Attribution: core-field-guides.*

`wp-cron.php` raises the PHP memory limit to `WP_MAX_MEMORY_LIMIT` when the current limit is lower. The `cron_memory_limit` filter changes the target for this entry point. Jobs run directly through `wp cron` in WP-CLI use their own process limits.

## Plugin dependencies, assets, and loading

### Plugin dependency restrictions in 6.5

*Attribution: core-field-guides.*

The `Requires Plugins` header takes comma-separated plugin slugs. A dependency must be active before its dependent can be activated, can be deactivated once its dependents are inactive, and can be deleted once its dependents are uninstalled. Use `wp_plugin_dependencies_slug` to remap the slug WordPress resolves for a dependency.

### Legacy HTTP transports in 6.4

*Attribution: core-field-guides.*

`WP_Http_Curl`, `WP_Http_Streams`, and their transport-specific filters are deprecated. Use the public HTTP API for requests that previously called those transport classes directly.

### Script modules and removed script support

**Script modules in the dashboard in 6.6 (core-field-guides).**

Script modules can be enqueued in wp-admin as well as on the front end, so plugins can use the Script Modules API for their dashboard JavaScript.

**Script loader compatibility (7.0-guide).**

Classic scripts can declare dependencies on script modules. Remove the `script` entry from a theme's HTML5 support declaration because core has removed support for that entry.

**Internet Explorer conditional assets in 6.9 (core-field-guides).**

Core removes support for IE-specific conditionals on enqueued scripts and styles. Remove or replace conditional enqueue metadata when maintaining older themes or plugins.

### Speculative loading and configuration

**Built-in speculative loading (6.8).**

WordPress can preload a linked page on hover or click in supported browsers. Plugins or custom code can adjust this behavior.

**Speculative loading configuration (7.1).**

Hosts and site administrators can set speculative loading defaults with environment variables or constants.

### Automatic updates in Git worktrees in 7.2 Beta 5

*Attribution: 2026-11-wordpress-release-notes.*

WordPress 7.2 Beta 5 fixes automatic update handling for installations in Git worktrees. If you deploy WordPress from a worktree, check that background updates follow your update policy. [WordPress 7.2 Beta 5 release](https://wordpress.org/news/2026/11/wordpress-7-2-beta-5/)

## Theme regressions and maintenance testing

### Template loading after 6.9.2

*Attribution: 6.9.*

WordPress 6.9.2 could cause a blank front end when a theme supplied a stringable object as a template path. Version 6.9.3 fixes the regression, and `template_include` callbacks should return a string path.

### Theme CSS specificity in 6.6.2

*Attribution: core-releases.*

WordPress 6.6.2 fixes unexpected CSS specificity changes that affected some themes in 6.6. If theme styles changed after upgrading to 6.6, retest on 6.6.2 or later before adding CSS overrides. [WordPress 6.6.2 release](https://wordpress.org/news/2024/09/wordpress-6-6-2-maintenance-release/)

### Theme directory lookups in 6.4.2

*Attribution: core-releases.*

WordPress 6.4.2 fixes cases where stylesheet and theme directory lookups returned incorrect results. Retest any theme path workarounds on 6.4.2 or later. [WordPress 6.4.2 release](https://wordpress.org/news/2023/12/wordpress-6-4-2-maintenance-security-release/)

### Adjacent-post navigation in 6.9

*Attribution: core-field-guides.*

`get_adjacent_post()` generates different SQL. Review adjacent-post query customizations in Storefront and themes derived from it when upgrading to 6.9.

### First maintenance release for 6.5

*Attribution: core-releases.*

WordPress 6.5.2 is the first maintenance release on the 6.5 branch. The initial 6.5.1 package had an issue and was never released, so use 6.5.2 when testing against the first patched 6.5 release. [WordPress 6.5.2 release](https://wordpress.org/news/2024/04/wordpress-6-5-2-maintenance-and-security-release/)

## Security fixes and branch-specific availability

### WordPress 7.1.5 security fixes

*Attribution: 2026-11-wordpress-release-notes.*

Update the 7.1 branch to 7.1.5 or later for security fixes including potential remote code execution in the Template Part block, Multisite privilege escalation, and SQL injection. WordPress 7.2 RC2 includes the applicable fixes, and backports to eligible branches as far back as 4.7 were still rolling out at release. [WordPress 7.1.5 release](https://wordpress.org/news/2026/11/wordpress-7-1-5-release/)

### WordPress 7.1.4 security fixes

*Attribution: 2026-10-wordpress-release-notes.*

Update the 7.1 branch to 7.1.4 or later for a remote code execution fix in the core upgrade process, stored XSS and denial-of-service fixes in the Interactivity API, and a Notes access fix for posts the requesting user cannot edit. WordPress 7.2 Beta 3 includes the applicable fixes, and backports to eligible branches as far back as 4.7 were still rolling out at release. [WordPress 7.1.4 release](https://wordpress.org/news/2026/10/wordpress-7-1-4/)

### WordPress 7.1.3 security fixes

*Attribution: 2026-10-wordpress-release-notes.*

Update the 7.1 branch to 7.1.3 or later for fixes to WXR export, unauthenticated access to comments on private or unpublished posts, and the ability for users with the Author role to make posts sticky. Applicable backports to eligible branches as far back as 4.7 were still in progress at release. [WordPress 7.1.3 release](https://wordpress.org/news/2026/10/wordpress-7-1-3-maintenance-and-security-release/)

### Critical page-template fix in 7.1.2

*Attribution: 2026-09-wordpress-release-notes.*

Update the 7.1 branch to 7.1.2 or later to fix a critical page-template resolution flaw (CVE-2026-87902) that can lead to remote code execution under certain server and theme configurations. The fix shipped on all eligible older branches, back to 4.7. [WordPress 7.1.2 release](https://wordpress.org/news/2026/09/wordpress-7-1-2-release/)

### WordPress 7.1.1 security backports

*Attribution: 2026-09-wordpress-release-notes.*

The 7.1.1 security fixes were scheduled for backporting where needed to eligible branches as far back as 4.7. Those updates were still in progress when 7.1.1 shipped, so check the release for your branch to confirm it includes the applicable fixes. [WordPress 7.1.1 release](https://wordpress.org/news/2026/09/wordpress-7-1-1-maintenance-and-security-release/)

### Security update for Imagick and Ghostscript

*Attribution: 7.0.*

Update sites on the 7.0 branch to 7.0.4 or later for the fix affecting installations that use Imagick with Ghostscript.

### Forced updates in 7.0.2

*Attribution: 7.0.*

The 7.0.2 security release triggered forced automatic updates on affected sites. The applicable fixes also shipped in 6.9.5 and 6.8.6.

### Security fixes completed in 6.9.4

*Attribution: 6.9.*

Update sites on the 6.9 branch to 6.9.4 or later. This release completes the fixes for PclZip, Notes authorization, and getID3 that were still incomplete after 6.9.3.

### Security update coverage

*Attribution: 6.8.*

Branches 4.1 through 4.6 received their final releases when 6.8.2 shipped and no longer receive security updates. Sites on the 6.8 branch should install 6.8.3 promptly, and its security fixes were also made available to eligible branches as far back as 4.7.

### Security backports for 6.4.3

*Attribution: core-releases.*

The WordPress 6.4.3 security fixes were backported to older branches as far back as 4.1. When auditing a legacy installation for those fixes, check for the security release on its own branch. [WordPress 6.4.3 release](https://wordpress.org/news/2024/01/wordpress-6-4-3-maintenance-and-security-release/)

### Security backports for 6.0.3

*Attribution: core-releases.*

The WordPress 6.0.3 security release also updated older branches going back to 3.7. Those fixes were available on those branches at the time. [WordPress 6.0.3 release](https://wordpress.org/news/2022/10/wordpress-6-0-3-security-release/)

### Gradual password rehashing in 6.8

*Attribution: core-field-guides.*

WordPress switches the default password hash to bcrypt. Existing passwords continue to work and WordPress rehashes them on the next successful login.

## HTTPS trust and root certificates

### Bundled root certificates in 7.1.4

*Attribution: 2026-10-wordpress-release-notes.*

WordPress 7.1.4 updates its bundled root certificates following a revocation. This affects HTTPS connections that rely on an affected trust chain in the WordPress CA bundle. [WordPress 7.1.4 release](https://wordpress.org/news/2026/10/wordpress-7-1-4/)

### 1024-bit root certificate removal backported

*Attribution: 2026-11-wordpress-release-notes.*

The removal of 1024-bit root certificates from the WordPress CA bundle in 7.0 was backported to 6.9.12 and earlier branches as part of the 7.1.5 release. Check HTTPS integrations that rely on the bundled roots. [WordPress 7.1.5 release](https://wordpress.org/news/2026/11/wordpress-7-1-5-release/)
