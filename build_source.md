This wiki page it is used to explain how the build_source module is used.
The main function of this module is to download and install software, the difference from this and a normal apt-get package is that this module download the source code and compiles it for you, so you can get software that is not in the repositories of your system, it downloads the software from the url that you specify, unpacks it, configures, compiles and installs it.

#Url location
One can specify 3 types of URL
* **Wget**: The URL of a file, it supports http, https and ftp types
* **Git repository**: A standard git repository URL
* **Puppet file**: A file inside a puppet module with the structure nameOfModule/pathInsideFilesFolder

#Type of compilation
There are three types of compilation supported by this module:
* **Configure**: This is the default one, it does the typical configure, make, make install used to compile and install software from source.
* **Cmake**: This type of compilation, first of all ensure that the package cmake is installed, and afterwards it is used to prepare the software for the make and make install
* **Bootstrap**: In this type we also need to specify the builder, that is the program that the bootstrap.sh will generate in order to compile and install the software

#Parameters
* url: As stated before it is the url of the software to acquire
* type: The type of software installation as explained before, defaults to configure
* env: An array of environment variables e.g. ["FOO=abc","CC=gcc"]
* options: The options to pass to the configuration step (like for example the configure options) e.g. "--with-mpi=/usr/local/mpi"
* version: The version of the program you are installing
* srcDest: The location where you want to store the source files of the software
* dest: The location where to install the software
* defPrefix: This is the root place where to install the software, it defaults to /opt
* buildDir: Specifies the sub-folder where to perform the build of the software
* builder: (Only necessary in the bootstrap type) Specifies the program responible of building the software
* configDir: The sub-folder where one can find the configure inside the source files
* preConf: The command to run before the configure step
* packages: An array of apt-get pacakages that this software depends on e.g. ["libncurses","libcblas"]
* buildArgs: The arguments passed to the builder in order to build this pacakge

#Folder schema
When not overriden by the dest or srcDest parameter, these are the two folder schemas:
### Installation path:
`$defPrefix/$title/$version`
So if we are installing openmpi version 3.4 it would be /opt/openmpi/3.4
### Source code path:
`/usr/src/$title/$version`
The source of ompss 4.5 would be in /usr/src/ompss/4.5

#Environment module automatic creation
This module interacts with the [[Environment modules|environment_modules]] module to automatically create an enviroment_module out of each software installed, to do so it is needed that the parameter module_type is set, this is passed to the environment modules module as long as the following optional parameters(all this parameters are preceded by module_:
* modname: The codename of the environment module, when not specified it default to the name of the software
* app_name: The name given to the software, it is used the long name of the software, for example, if we are installing the GNU cross compiler, the name would be gcc and the app_name(this one) would be GNU cross compiler
* conflicts: An array with the modnames with which it has conflicts
* desc: A brief description of this software
* extra_vars: A hash maps containing any extra variables a part from the PATH, the MANPATH and the LD_LIBRARY_PATH needed byt this software
