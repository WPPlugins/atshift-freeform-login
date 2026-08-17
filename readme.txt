=== atshift Freeform Login ===
Contributors: atshift
Tags: login, custom login, login form, shortcode, branding
Requires at least: 6.5
Tested up to: 7.0
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Design a beautiful WordPress login screen and place a matching login form anywhere with a shortcode.

== Description ==

atshift Freeform Login helps administrators design a login screen that matches their site while continuing to use WordPress authentication.

The basic version includes:

* Background colors and images
* A site-title brand display
* Form placement and width controls
* Login form, button, link, and message colors
* Responsive fallback for narrow screens
* A live preview before applying changes
* A matching login form for site pages with the `[atshift_login]` shortcode
* Jetpack SSO compatibility

When Jetpack SSO is active, its WordPress.com login UI is styled without replacing Jetpack authentication. The shortcode uses Jetpack automatically and respects Jetpack settings that hide or bypass the local login form.

== Links ==

* Official website: [upf.at-shift.net/en/freeform-login](https://upf.at-shift.net/en/freeform-login/)

== Pro Add-on ==

The optional Pro add-on extends the designs created with the free plugin. It is installed alongside this free base plugin.

Pro adds custom logo images, precise position offsets, transparency, borders, corner radius, and detailed shadow controls. The free plugin remains usable without an add-on.

* Pro add-on: [Upgrade to Pro](https://upf.at-shift.net/en/freeform-login/#pricing)

== Shortcode ==

Use `[atshift_login]` to place a login form styled by this plugin on a site page.

Optional attributes include `redirect`, `show_lost_password`, `remember`, `jetpack`, and `class`.

Use `[atshift_login jetpack="hide"]` only when local username and password login remains available.

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/`.
2. Activate the plugin.
3. Open Settings > atshift Freeform Login in the WordPress administration menu.
4. Configure and save the design.
5. Enable login-screen application after reviewing the preview.

== Screenshots ==

1. Freeform Login settings screen with a live preview and responsive design controls.

== Related Projects ==

* [atshift User Profile Fields](https://wordpress.org/plugins/atshift-user-profile-fields/) - add custom fields and organize WordPress user profile screens.
* [at-shift Fields](https://wordpress.org/plugins/atshift-fields-maintenance-for-custom-field-suite/) - arrange custom fields for posts and custom post types with a similar field-building experience.

== Changelog ==

= 1.0.0 =
* Initial release with responsive login customization, shortcode output, and Jetpack SSO compatibility.
