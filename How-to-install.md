# Installation process
First make sure, that your website (hosting) meets the [system requirements](https://github.com/rvalitov/widgetkit-map-ex/wiki/System-requirements).

## Required software
Before you begin, please, make sure that you have access to your website to upload files into arbitrary directories. This can be done in various ways:

* **Program for [FTP protocol](https://en.wikipedia.org/wiki/File_Transfer_Protocol)**. Usually every hosting supports this protocol. You can use any FTP program, e.g. free [FileZilla Client](https://filezilla-project.org/) or [others](https://en.wikipedia.org/wiki/Comparison_of_FTP_client_software). The authentication credentials and settings must be provided by your hosting. 
* **Program [SFTP protocol](https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol)**. This protocol also allows to upload and manage files. It's recommended to use free [Bitwise SSH Client](https://www.bitvise.com/ssh-client), because it has easy graphical interface. You may use other [software](https://en.wikipedia.org/wiki/Comparison_of_SSH_clients) if you want. The authentication credentials and settings must be provided by your hosting. 
* **File Manager plugin/component**. Usually Joomla and Wordpress allow you to upload files only into a limited set of directories. You can install a special plugin/component that will remove this limitation and will allow you to manage files in any directory of your website. You may use the following free plugins:
	* for Joomla: [eXtplorer](http://extensions.joomla.org/extension/extplorer) or choose any other appropriate alternative tool in the [Joomla! Extension Library](http://extensions.joomla.org/tags/file-management).
	* for Wordpress: [File Manager](https://wordpress.org/plugins/file-manager/) or choose any other appropriate alternative tool in the [Wordpress Plugin Directory](https://wordpress.org/plugins/)
* **Hosting provider's control panel**. Many hosting providers usually give access to control panel of the website (e.g. cPanel) where you can find a tool called something like "Web File Manager" that allows to easily upload files to the website. Please, refer to your hosting's documentation for more information.

If you experience any troubles with uploading files to your website, please, contact your hosting for support.

## For Joomla!
1. Download the [latest release](https://github.com/rvalitov/widgetkit-map-ex/releases/latest) of the widget.
2. Extract the folder _map_ex_ from the downloaded archive to _/administrator/components/com_widgetkit/plugins/widgets_ on your website, so that you will have a folder _/administrator/components/com_widgetkit/plugins/widgets/map_ex_.

After successful installation you should see the widget in the widgetkit control panel page, so that you can select it from the list:
![MapEx widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/widgets-list.jpeg)

## For Wordpress
1. Download the [latest release](https://github.com/rvalitov/widgetkit-map-ex/releases/latest) of the widget.
2. Extract the folder _map_ex_ from the downloaded archive to _/wp-content/plugins/widgetkit/plugins/widgets_ on your website, so that you will have a folder _/wp-content/plugins/widgetkit/plugins/widgets/map_ex_.

After successful installation you should see the widget in the widgetkit control panel page, so that you can select it from the list.

# Additional information
We use "clean" and "neat" approach according to the official Yootheme's manual:

* [Custom widgetkit plugin](http://yootheme.com/widgetkit/documentation/customizing/custom-widget-plugin)
* [Where to store your customizations](https://yootheme.com/widgetkit/documentation/customizing/where-to-store-your-customizations)

Such approach allows you to:

* keep original Yootheme's Widgetkit source files
* preserve original Yootheme's functionality
* safely do updates to Yootheme's files (download new versions of Widgetkit 2), keeping our new widget (modifications won't be overwritten during update process) 