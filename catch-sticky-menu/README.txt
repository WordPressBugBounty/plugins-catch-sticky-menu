=== Catch Sticky Menu ===
Contributors: catchplugins, catchthemes, sakinshrestha, pratikshrestha, maheshmaharjan
Donate link: https://catchplugins.com/plugins/catch-sticky-menu/
Tags: sticky, sticky-menu, fixed, navigation
Requires at least: 5.9
Requires PHP: 7.4
Tested up to: 7.2
Stable tag: 2.0.1
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Catch Sticky Menu is a lightweight, simple yet feature-rich free WordPress plugin for sticky menu that allows you to lock the menu on your website.

== Description ==

Catch Sticky Menu is a lightweight, simple yet feature-rich free WordPress plugin for sticky menu that allows you to lock the menu on your website. The plugin is extremely easy to use; even for the beginners. Catch Sticky Menu prevents your menu from disappearing when the user scrolls down the pages. Catch Sticky Menu sure has been designed to lock down the menu, however, you can make any element on your website sticky. You can make your website elements—Call to Action, your logo and more—sticky with Catch Sticky Menu. It comes with features like menu selector, sticky background color, sticky z index, sticky opacity, and more. Additionally, you also have the option to whether or not display the sticky menu on the homepage only. Download Catch Sticky Menu today and highlight your menu by making them “sticky”.

== Screenshots ==

1. Main Image
2. Main Page

== Installation ==

The easy way (via Dashboard) :

* Go to Plugins > Add New
* Type in the **Catch Sticky Menu** in Search Plugins box
* Click Install Now to install the plugin
* After Installation click activate to start using the **Catch Sticky Menu**
* Go to **Catch Sticky Menu** from Dashboard menu

Not so easy way (via FTP) :

* Download the **Catch Sticky Menu**
* Unarchive **Catch Sticky Menu** plugin
* Copy folder with catch-sticky-menu.zip
* Open the ftp \wp-content\plugins\
* Paste the plug-ins folder in the folder
* Go to admin panel => open item "Plugins" => activate **Catch Sticky Menu**
* Go to **Catch Sticky Menu** from Dashboard menu

== Changelog ==

= 2.0.1 (Released: December 30, 2026) =
* Compatibility check up to WordPress 7.2.
* Updated deprecated jQuery code for jQuery 4 compatibility.

= 2.0 (Released: May 25, 2026) =
* Bug Fixed: Settings could not be saved reliably due to broken nonce verification logic inside the settings callback — nonce is now handled correctly by the Settings API
* Bug Fixed: Nested HTML form tags on the settings page caused invalid markup and unpredictable browser behaviour — outer wrapper is now a div
* Bug Fixed: Catch Themes/Plugins tab toggle passed unsanitized values through AJAX, leaving the saved option name open to injection
* Bug Fixed: Dynamic CSS class on the admin toggle was output without escaping
* Bug Fixed: Public-facing JavaScript was enqueued in the document head instead of the footer
* Bug Fixed: PHP function name lacked required plugin prefix, risking conflicts with other plugins
* Bug Fixed: Several variable names at global scope lacked the required plugin prefix
* Bug Fixed: Direct file access protection missing from public class and internationalization class files
* Bug Fixed: Translations were being loaded manually, overriding WordPress's automatic translation loading (deprecated since WordPress 4.6)
* Bug Fixed: Added missing in_footer parameter to admin theme-browser script enqueue
* Bug Fixed: Removed console.log debug statements from public JavaScript
* Compatibility check up to version 7.0

= 1.8 (Released: February 24, 2026) =
* Bug Fixed: Fixed JS enqueue path for adding catch themes tab item in Themes add theme section
* Bug Fixed: WordPress.Security.EscapeOutput.OutputNotEscaped
* Bug Fixed: missing_direct_file_access_protection
* Bug Fixed: WordPress.WP.I18n.TextDomainMismatch
* Bug Fixed: plugin_header_invalid_plugin_uri
* Compatibility check up to version 6.9

= 1.7.5 (Released: May 13, 2025) =
* Compatibility check up to version 6.8

= 1.7.4 (Released: April 17, 2024) =
* Compatibility check up to version 6.5

= 1.7.3 (Released: November 15, 2023) =
* Compatibility check up to version 6.4

= 1.7.2 (Released: November 16, 2022) =
* Compatibility check up to version 6.1

= 1.7.1 (Released: February 24, 2022) =
* Compatibility check up to version 5.9

= 1.7 (Released: September 18, 2021) =
* Bug Fixed: Security issue on ajax calls

= 1.6.3 (Released: August 05, 2021) =
* Compatibility check up to version 5.8

= 1.6.2 (Released: March 07, 2020) =
* Compatibility check up to version 5.7

= 1.6.1 (Released: August 19, 2020) =
* Bug Fixed: Issue in add new theme page

= 1.6 (Released: August 11, 2020) =
* Bug Fixed: option name typo
* Compatibility check up to version 5.5

= 1.5 (Released: March 13, 2020) =
* Compatibility check up to version 5.4

= 1.4 (Released: November 12, 2019) =
* Compatibility check up to version 5.3

= 1.3 (Released: August 20, 2019) =
* Added: Tooltip for info icons
* Added: Option to turn off Catch Themes and Catch Plugins tabs
* Compatibility check up to version 5.2
* Updated: Catch Themes and Catch Plugins tabs displaying code
* Updated: Default value of z-index

= 1.2 (Released: February 21, 2019) =
* Compatibility check up to version 5.1

= 1.1 (Released: December 12, 2018) =
* Added: Desktop Font Size
* Added: Mobile Font Size
* Added: Text Color
* Compatibility check up to version 5.0

= 1.0.0 (Released: November 16, 2018) =
* Initial Release
