=== TMKhan Builders & Developers ===

A one-page landing theme for TMKhan Builders & Developers.
Requires WordPress 6.0+ and PHP 7.4+.

== Install ==

1. WordPress admin › Appearance › Themes › Add New › Upload Theme.
2. Choose tmkhan-theme.zip, click Install Now, then Activate.
3. The landing page appears on the home page automatically.
   (To show it on another page instead, edit that page and pick the
   "TMKhan Landing Page" template.)

== Set up (Appearance › Customize) ==

* TMKhan Landing Page › Contact details — office address, phone, email, office hours.
  Empty fields are hidden on the live site.
* TMKhan Landing Page › Enquiry form — where enquiries are emailed
  (defaults to the site admin email). To use Contact Form 7, WPForms or
  similar instead, paste the plugin's shortcode here.
* TMKhan Landing Page › Project photos & links — a photo and optional link
  for each of the four projects, plus an optional hero image that replaces
  the masterplan drawing.
* Site Identity — upload a Site Icon (use assets/img/tmkhan-site-icon-512.png
  from the logo pack). The built-in SVG favicon is used until you do.
  The header already shows the TMKhan logo; uploading a Logo here replaces it.
* Menus — optional. Without a menu, the header links to the page sections.
  For custom menus, use links like  /#about  /#projects  /#expertise  /#contact

== Email delivery ==

The built-in form uses wp_mail(). Many hosts need an SMTP plugin
(e.g. WP Mail SMTP) for mail to arrive reliably.

== Credits ==

Fonts: Cinzel, Cormorant Garamond and Manrope, SIL Open Font License 1.1 (assets/fonts/OFL-*.txt),
self-hosted — no requests to Google Fonts.
