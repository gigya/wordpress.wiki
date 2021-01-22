# Change Log
  
# Description
This page outlines the changes in new releases of the Gigya WordPress GConnector.  
  
The User Deletion module for use with the Gigya WordPress GConnector was released as a separate installation on May 21, 2018. Click here for the User Deletion Change Log.  
  
## Version 6.0 - July 21, 2020  
Update - Added support for Application Keys using RSA Private keys. (Note you can not yet use RSA keys with Dynamic Sessions).  
## Version 5.11 - April 6, 2020  
Update - It is now possible to separately configure the session settings for Remember Me.  
Fixed - An issue in the REST API extension.  
## Version 5.10 - February 18, 2020  
Update - Added validation to custom screen-sets. You now must select screen-sets from a drop-down list of available screen-sets instead of free-typing the name. This will resolve issues with attempting to use screen-sets that don't exist or are misspelled.  
Fixed - Resolved an incompatibility with PHP 5.x.  
## Version 5.9 - September 8, 2019
Added the ability to sync data from Gigya to WordPress independent of any individual user action (offline sync).  
Updated UI to SAP guidelines.  
User Deletion Module - Updated to v1.2.1 and fixed a compatibility issue with PHP 5.x  
## Version 5.8.1 - April 28, 2019
Added license information – Apache v2 license.  
## Version 5.8 - April 11, 2019
Added the ability to use custom screen-sets, i.e., for supporting consent or subscription screens.  
## Version 5.7.8 - March 25, 2019
Fixed an issue configuring the plugin caused by internal changes.  
## Version 5.7.7 - October 29, 2018
Improved error handling in multisites.  
Fixed an issue with login to a child site in multisite setups.  
## Version 5.7.6 - August 20, 2018
Fixed multiple issues with plugin configuration on multi-site (network) setups.  
Fixed edit user profile administrator page redirecting to the admin's own profile edit page.  
## Version 5.7.5 - April 11, 2018
Fixed a bug that was causing Gigya logout to sometimes not complete.  
## Version 5.7.4 - April 1, 2018
Bug fixes  
## Version 5.7.3 - March 25, 2018
bug fixes  
## Version 5.7.2 - March 20, 2018
Full encryption of the secret key  
In order for the new version to work, you must re-enter your credentials (application key and secret)  
Removed Follow Bar  
Bug fixes  
## Version 5.6  
Support for Gigya-led session management, including fixed and sliding user sessions  
Support for Russia and China data centers  
Removed Activity Feed  
Bug fixes  
## Version 5.5
The GConnector authentication is now done using an application key and secret, rather than a partner secret, for security reasons.  
In order for the new version to work, you must change the existing credentials (partner secret) to new ones (application key and secret).  
Custom field mapping: You can now flexibly map any Gigya field to a Wordpress field.  
Users are now synced between Gigya and Wordpress based on their Gigya UID, and not on their email addresses.  
If a duplicate user is detected, they are no longer deleted. Instead, an error is displayed.  
 
Important!  
  
All versions below (and including) 5.2.2.2 have been deprecated. You must upgrade to the latest version if you are currently using any of the following versions of our GConnector For Wordpress.  
  
## Version 5.2.2.2
Support for new Wordpress versions 4.7.x, 4.8.x  
Bug fixes.  
Version 5.2.2  
Bug fix to SSO.  
Version 5.2.1  
Minor bug fixes.  
## Version 5.2
For security reasons, the Gigya Secret Key can now only be viewed or edited by privileged users. By default only by network admins (in a multi-site installation) or admins (in a single-site installation). Learn more in Roles and Permissions.  
Security enhancements.  
## Version 5.1.1
Fixed a Gigya breaking change: Strings must be enclosed with quotes.  
## Version 5.1
Support Gigya Widgets as WordPress Shortcodes. Enabling you to embed the widgets anywhere on your site.  
Mapping Gigya User Fields to WordPress Fields via admin UI - You can configure which fields to map. As a consequence, when a user registers the data will be copied from the Gigya fields to the corresponding mapped WP fields.  
Please refer to User Management Settings.  
RaaS: Admin Login Roles configuration - enables you to configure which roles are permitted to login via regular WP login UI, rather then RaaS login. Learn more in Admin Users, Roles & Permissions.  
Social Login & Add-Connection widgets upgraded to V2  
Support WP 4.0 and 4.1  
Support Australia data center and "other" data centers.  
RaaS: updated to new screensets  
Support Follow Bar in administration  
## Version 5.0
The Plugin has been rewritten, providing improved architecture, administration and security. To upgrade from the previous section - please refer to Upgrading the Gigya WordPress Plugin from version 4.x to 5.x guide.  
Gigya's Customer Identity Integration  
Gigya's R&R  
Added SEO support in the Comments and Rating&Reviews plugins, meaning the comments/reviews content is searchable by the main search engines.
All Gigya social plugins are provides as WP widgets that can be placed anywhere on your site.  
## Version 4.0
Gigya's Reactions bar  
Gigya's Loyalty - Gamification and User Behavior  
Gigya's Activity Feed (Deprecated as of February 6th, 2017).  
Upgraded Comments plugin (to version 2)>  
Support connecting to an alternative data centers (e.g. Europe data center)  
Improved administration  
Integrated Google Analytics  
Gigya debug log  
## Version 3.0.5
Security update  
Bug fixes  
## Version 3.0
Option to choose the position of the share bar plugin.  
Improve the integration of Gigya comments with the Wordpress comments.  
Call Gigya notifyLogin for user logging in with site credentials for better integration with Gigya plugins.  
Option to select which JQuery version to be used by gigya plugin.  
Support Gigya Login widget as a shortcode - enables site owners to embed the Login widget anywhere on the site template without a sidebar.  
Bug fixes  
## Version 2.0.6
Gigya's Comments plugin  
Bug fixes  
## Version 2.0.5
Support Wordpress networks  
New customized Share bar including Facebook like button and Google+1.  
Bug fixes  
User Deletion Change Log  
  
## User Deletion Version 1.2 - May 21, 2018
User deletion module, installed separately from the core WordPress module, is now available.  
