# Description
This page outlines the changes in new releases of the Gigya WordPress GConnector.  
  
The User Deletion module for use with the Gigya WordPress GConnector was released as a separate installation on May 21, 2018. Click here for the [User Deletion Change Log](#User-Deletion-Change-Log).  
  
Version 6.5.0 (**Latest**):
- Changed package name to gigya/gigya-wordpress (!) for more practical automated installation.
- Graceful failure when Composer dependencies have not been installed.
# Version 6.4.0:
- It is now possible to control internal SAP CDC plugin logging, regardless of the debug level set in WordPress. Logs are written to a separate internal log file.
# Version 6.3.0:
- Improved validation in the field mapping configuration, so that it is now possible to catch non-existent fields and other issues at the configuration stage.
- Fixed an issue where actions added by the plugin could not be overridden.
- Fixed a possible login issue when using private/public key pair authentication.
# Version 6.2.0:
- Added a report that can be generated to find out which users are not synchronized between WordPress and SAP CDC.
- Added a configuration option for user verification by UID only (recommended).
- Fixed an issue when the Override WordPress Link option was unchecked.
# Version 6.1.1:
- Updated CN data center host name.
- Fixed possible PHP notices/warnings in the admin UI.
# Version 6.1.0:
- Removed social features deprecated in SAP CDC, such as comments, game mechanics, share UI, etc.
    **If you are still using these features, they will stop working even in prior versions of the plugin!** Please contact SAP CDC support for more information.
Version 6.0.3:
- Fixed JavaScript loading from SAP CDN not under gigya.com domains.
- SAP JavaScript is now only retrieved via HTTPS.
- Added a new way to install SAP CDC plugin with Composer (contrib. Alexisferat).
# Version 6.0.2
- Removed RSA private key format validation to allow additional PK formats supported by SAP CDC.
# Version 6.0.1
- Fixed a logout issue with dynamic session.
- Changed all admin calls to SAP CDC to use HTTPS by default.
- Added environment information to additional SAP CDC calls for better debugging.
## Version 6.0 - July 21, 2020  
- Update - Added support for Application Keys using RSA Private keys. (Note you cannot yet use RSA keys with Dynamic Sessions.) 
- Dropped PHP 5.x support (!)
- It is now necessary to require SAP CDC's PHP SDK as a Composer dependency (!)
- Added a Composer file to the plugin for easier installations. The plugin now requires an external dependency.
## Version 5.11.1
- Update: All admin calls to SAP CDC now use HTTPS by default.
## Version 5.11 - April 6, 2020  
- Update - It is now possible to separately configure the session settings for Remember Me.  
- Fixed - An issue in the REST API extension.  
## Version 5.10 - February 18, 2020  
- Update - Added validation to custom screen-sets. You now must select screen-sets from a drop-down list of available screen-sets instead of free-typing the name. This will resolve issues with attempting to use screen-sets that don't exist or are misspelled.  
- Fixed - Resolved an incompatibility with PHP 5.x.  
## Version 5.9 - September 8, 2019
- Added the ability to sync data from Gigya to WordPress independent of any individual user action (offline sync).  
- Updated UI to SAP guidelines.  
- User Deletion Module - Updated to v1.2.1 and fixed a compatibility issue with PHP 5.x  
## Version 5.8.1 - April 28, 2019
- Added license information – Apache v2 license.  
## Version 5.8 - April 11, 2019
- Added the ability to use custom screen-sets, i.e., for supporting consent or subscription screens.  
## Version 5.7.8 - March 25, 2019
- Fixed an issue configuring the plugin caused by internal changes.  
## Version 5.7.7 - October 29, 2018
- Improved error handling in multisites.  
- Fixed an issue with login to a child site in multisite setups.  
## Version 5.7.6 - August 20, 2018
- Fixed multiple issues with plugin configuration on multi-site (network) setups.  
- Fixed edit user profile administrator page redirecting to the admin's own profile edit page.  
## Version 5.7.5 - April 11, 2018
- Fixed a bug that was causing Gigya logout to sometimes not complete.  
## Version 5.7.4 - April 1, 2018
- Bug fixes  
## Version 5.7.3 - March 25, 2018
- Bug fixes  
## Version 5.7.2 - March 20, 2018
- Full encryption of the secret key  
   For the new version to work, you must re-enter your credentials (application key and secret)  
- Removed Follow Bar  
- Bug fixes  
## Version 5.6  
- Support for Gigya-led session management, including fixed and sliding user sessions  
- Support for Russia and China data centers  
- Removed Activity Feed  
- Bug fixes  
## Version 5.5
- The GConnector authentication is now done using an application key and secret, rather than a partner secret, for security reasons.  
    For the new version to work, you must change the existing credentials (partner secret) to new ones (application key and secret).  
- Custom field mapping: You can now flexibly map any Gigya field to a Wordpress field.  
- Users are now synced between Gigya and Wordpress based on their Gigya UID, and not on their email addresses.  
- If a duplicate user is detected, they are no longer deleted. Instead, an error is displayed.  
 
**Important!**  
  
**All versions below (and including) 5.2.2.2 have been deprecated. You must upgrade to the latest version if you are currently using any of the following versions of our GConnector For Wordpress.**  
  
## Version 5.2.2.2
- Support for new Wordpress versions 4.7.x, 4.8.x  
- Bug fixes.  
Version 5.2.2  
- Bug fix to SSO.  
- Version 5.2.1  
- Minor bug fixes.  
## Version 5.2
- For security reasons, the Gigya Secret Key can now only be viewed or edited by privileged users. By default only by network admins (in a multi-site installation) or admins (in a single-site installation). Learn more in Roles and Permissions.  
- Security enhancements.  
## Version 5.1.1
- Fixed a Gigya breaking change: Strings must be enclosed with quotes.  
## Version 5.1
- Support Gigya Widgets as WordPress Shortcodes. Enabling you to embed the widgets anywhere on your site.  
- Mapping Gigya User Fields to WordPress Fields via admin UI - You can configure which fields to map. As a consequence, when a user registers the data will be copied from the Gigya fields to the corresponding mapped WP fields.  
    Please refer to User Management Settings.  
- RaaS: Admin Login Roles configuration - enables you to configure which roles are permitted to login via regular WP login UI, rather then RaaS login. 
    Learn more in Admin Users, Roles & Permissions.  
- Social Login & Add-Connection widgets upgraded to V2  
- Support WP 4.0 and 4.1  
- Support Australia data center and "other" data centers.  
- RaaS: updated to new screensets  
- Support Follow Bar in administration  
## Version 5.0
- The Plugin has been rewritten, providing improved architecture, administration and security. To upgrade from the previous section - please refer to [Upgrading the Gigya WordPress Plugin from version 4.x to 5.x](#Upgrading-to-Version-5.7.x) guide.  
- Gigya's [Customer Identity](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/414f36ba70b21014bbc5a10ce4041860.html?) Integration.  
- Gigya's R&R  
- Added SEO support in the Comments and Rating&Reviews plugins, meaning the comments/reviews content is searchable by the main search engines.
- All Gigya social plugins are provides as WP widgets that can be placed anywhere on your site.  
## Version 4.0
- Gigya's Reactions bar. 
- Gigya's Loyalty - Gamification and User Behavior.  
- Gigya's Activity Feed (Deprecated as of February 6th, 2017).  
- Upgraded Comments plugin (to version 2)>.  
- Support connecting to an alternative data centers (e.g. Europe data center).  
- Improved administration.  
- Integrated Google Analytics.  
- Gigya debug log.  
## Version 3.0.5
- Security update.  
- Bug fixes.  
## Version 3.0
- Option to choose the position of the share bar plugin.  
- Improve the integration of Gigya comments with the Wordpress comments.  
- Call Gigya notifyLogin for user logging in with site credentials for better integration with Gigya plugins.  
- Option to select which JQuery version to be used by gigya plugin.  
- Support Gigya Login widget as a shortcode - enables site owners to embed the Login widget anywhere on the site template without a sidebar.  
- Bug fixes  
## Version 2.0.6
- Gigya's Comments plugin.  
- Bug fixes.  
## Version 2.0.5
- Support Wordpress networks.  
- New customized Share bar, including Facebook **Like** button, and Google+1.  
- Bug fixes.  
- User Deletion Change Log.  
  
## User Deletion Version 1.2 - May 21, 2018
User deletion module, installed separately from the core WordPress module, is now available.  

# Upgrading to Version 5.7.x

Customers who already use the Gigya plugin on a version lower than version 5.5 will need to upgrade to version 5.7.x.

Note that this is a significant upgrade incorporating changes in the settings and in the database.

**Caution:
*Before upgrading the Gigya plugin, you must make a backup copy of your WordPress database. We advise testing the upgrade in a development environment, rather than immediately running it in a production environment.***

## Transferring Existing Settings

The upgrade process automatically transfers version 4.x settings to the new version 5.x environment. Please review the plugin after the upgrade and verify that your settings remain unchanged. The system keeps a copy of the version 4.x settings so that you can easily revert the upgrade.

Transferring Additional Parameters settings from version 4.x to version 5.x: The format used to store and enter Additional Parameters has changed and will now incorporate JSON (JavaScript Object Notation). Every effort has been made to ensure that settings are upgraded seamlessly, however customers are requested to check that the upgrade retains previously defined Additional Parameters.

## Upgrade Steps

1. Back up your WordPress database.
2. Deactivate the existing Gigya plugin (go to the Plugins page in the WordPress dashboard and press Deactivate on Gigya - Social Infrastructure).
Rename or move the old Gigya plugin directory.
3. Download the Gigya WordPress plugin from [here](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwordpress.org%2Fextend%2Fplugins%2Fgigya-socialize-for-wordpress%2F). 
4. Activate the new Gigya plugin (in the Plugins page of the WordPress dashboard, press Activate on Gigya - Make Your site Social).
5. Make sure you re-enter your **application secret**.
6. Review the new plugin's settings to ensure that all your previous settings have been restored: Please make sure you read our new guide: [Gigya Plugin Configuration](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417ff4d370b21014bbc5a10ce4041860.html?).
7. Review your WordPress site to make sure that all widgets are displayed correctly.
8. **Optional**: The Global Settings tab of the version 5.0 Gigya plugin provides a "Database cleaner after upgrade" button, which will remove all traces of version 4.0 from your database. The database cleaner should not be run until you are fully satisfied that the upgrade has been successful, as it prevents reversion to version 4.0. In addition, you should back up your database before running the database cleaner.

