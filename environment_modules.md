This module installs the environment modules, this software changes the environment variable of the shell in order to make it easier to use the software installed across the system

This module has a custom defined type named generate_module, which is the one used by [[Build source|build_source]] to generate the environment module this accepts differents parameters to generate the module files
#Parameters
* prefix: Where the software is installed 
* type: Defines the type of the software(tool,compiler,library...)
* modname: The codename of the software, it defaults to the title
* app_name: The application long name it defaults to the title
* conflicts: An array containing all the modules it collides with, it defaults to an array only containing itself
* desc: A little description of the software
* version: The version of the software, it defaults to default
* extra_vars: A hash map of any needed variables by the software as keys and their values as values
