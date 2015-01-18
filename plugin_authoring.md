# Writing ospi plugins

## Introduction
The plugins system for ospi has been kept as simple as possible with the intention of allowing both experienced programmers and beginners to add new features to the program without needing to change the core code. You can experiment with new ideas without breaking the main program.

## How plugins work
When the core ospi.py program starts up, one of the last things that happens is to load any files in the plugins directory that have the group permission set to executable. This setting allows a plugin to be easily enabled or disabled.

Plugins are able to interact with the core program by shareing the program's variables. This is acomplished by importing one or more of the core program's modules into the plugin.

The core program also broadcasts a signal when a significant change occurs. The signals can be used to trigger functions in plugins without the need for plugins to keep checking variables (polling). There is an example plugin named signalling_example.py that contains a simple function for each of the signals the core program broadcasts. When the program is started manually from the command line, they print a message to the console when a signal is recieved. The example functions can be copied into your plugin as a starting point.

There is a simple one-line statement near the start of a plugin's code that causes the plugin to be added to the drop-down list of plugins on the menu bar of the core program's web interface. It can be configured to link the plugin's name in the menu to a set-up or information page for the plugin. Not all enabled plugins are added to the menu. For example the mobile_app and signalling_example plugins do not have any user configurable settings so they are not shown.

## Parts of a plugin
A plugin is basically a small python program that can interact with, or run in parallel with the main ospi.py program. It can include files of various types which provide features such as:
- A settings and data display page (html template file)
- User documentation (html pag(s))
- A configuration file for storing settings (json or txt file)
- Data files for temporary data (json or txt file)
- A "manafest" file which lists each file of the plugin allong with a destination path for installation and s brief description of the plugin.

## Getting started


