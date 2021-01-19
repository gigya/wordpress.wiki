Welcome to the Gigya Wordpress GConnector wiki!

**This is a test. Please use documentation located at https://developers.gigya.com/display/GD/WordPress until this message is no longer present.**

# Overview
The Gigya Plugin for WordPress allows you to integrate Gigya's customer identity management platform throughout your WordPress site. With the Gigya plugin, you can easily build and maintain secure and scalable registration, authentication, profile management, data analytics and third-party integrations. Increase registrations and identify customers across devices, consolidate data into rich customer profiles, and provide better service, products and experiences by integrating data into marketing and service applications.

# Version and Compatibility
Gigya's WordPress GConnector is compatible with:

WordPress versions 4.2.0 – 5.4.2  
PHP versions 7.0 – 7.4.3  
To view the version of your Gigya WordPress plugin, go to the WordPress Admin Panel and select Gigya > Global Settings.  

View update details on the latest and earlier versions in our change log .

# Main Features
## Customer Identity Management  
The Gigya plugin provides two main customer identity management packages:

## Registration-as-a-Service (RaaS)
An end-to-end user management system package. This platform offers a comprehensive cloud-based user registration system that supports login by social networks while allowing sites to maintain a unified user database for both social and traditional site authentication. For additional information and advanced implementation options see Customer Identity.
## Social Login
The Gigya plugin can be used as an external authentication system, allowing users to sign up to your site using their social networks. As with standard WordPress registration, new WordPress user accounts will be created in the process.

## Administration & Configuration
All features and user interfaces are fully configurable, require little time to install and can be controlled from the WordPress dashboard.

# Implementing the Gigya Plugin in Your Site
Implementation of the Gigya plugin follows three stages:  
  
## Installing the Gigya Plugin for WordPress
Installing Gigya's WordPress plugin is easy and does not require any programming skills.  
<i>If you are already using an older (4.x) version of the plugin, see Upgrading the Gigya WordPress Plugin instead.</i>  
  
## Gigya Plugin and Widget Configuration
The plugin requires some basic configuration. Some widgets need to be enabled before you can use them.  
  
## Adding the Gigya Widgets
As a final step, you may choose which widgets to add and where you want them in your site. Alternatively, you may Use Gigya's WordPress Shortcodes for embedding Gigya widgets in your site with greater degree of flexibility.  
  
For compatibility with multi-site WordPress installations, see Using the Gigya Plugin in Multi-Site Installations.   
  
For advanced users we provide Advanced Customization options for customizing the implementation through code using Actions and Filters.  

# Installing the Gigya Plugin for WordPress
Note that there are two modules for WordPress  
* The core module  
* The user deletion module.  
  
If you are not using Gigya's user deletion module, you should **not** install it.  

## Downloading and Installing the Core Module
<i>If you are already using an older (4.x) version of the plugin, see Upgrading the Gigya WordPress Plugin instead.</i>  
  
Follow the installation steps below:  

* You must have an active Gigya/CDC account.
* Access the Gigya Site Settings page and follow the steps described in the Setup Wiki page. Make sure you enable status updates in Facebook by checking the Enable publishing user actions checkbox on the Permissions page (see Permissions for a detailed explanation).  
  
<i>For setting up the Gigya plugin for WordPress multi-site installations, see Using the Gigya Plugin in Multi-Site Installations.</i>  

* Download the Gigya Plugin for WordPress here our Github, here: https://github.com/gigya/wordpress  
* Access your site’s server through an FTP application and upload (copy) the plugin's unzipped folder to the /wp-content/plugins folder.  
* In your WordPress Administration Panel, click Plugins in the main menu.  
* You should see your new plugin listed:  <img src="https://developers.gigya.com/download/attachments/8557977/Activate_plugin.gif?version=1&modificationDate=1431458775000&api=v2&effects=border-simple,blur-border" />



.