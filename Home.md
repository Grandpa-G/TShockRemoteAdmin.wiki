#TShockRemoteAdmin#

This tool provides a method to remotely control many operational aspects of at TShock (Terraria) server. The tool is based upon REST API extensions and operates by using a standalone Java program.

An extension (dll) is required to augment the existing REST API functions to provide a more robust set of capabilities used to manage the server. The dll must be placed in the plugin folder similar to all other TShock plugins.

###Getting Started###

The zip download must be extracted into a folder of your choice from which you will run the tool. A subfolder will be created name "resources" which contain various helper files for the tool. The file ExtraAdminRESTAPI.dll must be manually copied into the server's TShock ServerPlugins folder. A restart of the server will allow the new .dll file to be recognized.

###Enable RESTAPI#
To use the API first it must be enabled.  You can enable it through the config.json file that is created by the TShock server.

To enable the REST API find the following lines in the config.json file (choose a port that is open to your TShock server):
 
"RestApiEnabled": false,
"RestApiPort": 7878,

Change the "false" to "true" and restart the server.

###Java Requirement#
To start the remote Admin tool, you must have java installed on the same machine. The version of java must be at least version 7. You may check your version by opening a command level (terminal) windows and typing

java -version

The second digit indicates the version level referenced.

###Starting the Remote Admin tool#
To start the Remote Admin tool, open a command level window, navigate to the folder where you unzipped the files and enter the following command -

java -jar TShockAdmin.jar

