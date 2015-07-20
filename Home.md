Puppet is a configuration management solution that allows one to define the state of any IT infrastructure, and then automatically enforces this desired state,it uses a set of configuration files called modules and manifests, in these files it is specified the desired state of the IT infrastructure one wants to manage, in this repository one can find the modules and manifests used in the Mont-Blanc project to manage all the different ARM mini-clusters and also the Mont-Blanc prototype, with this files puppet installs and manages the project's software stack so that each machine where it is used becomes a fully functional HPC node.

It is very important to take into account that puppet is a declarative language, so we need to bare in mind that we are specifying a final state in the machine not the way to reach that final state, we just need to explain to puppet how we want the machine to be and it takes care to make it happen. It is nearly the opposite of a procedural language as it is bash script or C.

Manifests are standard text files that contain puppet code, the core of this language resides on declaring resources, a resource is a desired state of a part of your IT infrastructure, like for example, having the user john, the file /tmp/foo with specific permisions, a package installed, etc etc, anything that is not a resource declaration is just exists to add flexibility and convenience to the way resources are declared. Puppet has a lot of predefined resources but one can extend the ones available with modules.

Modules are self-contained bundles of puppet code and data, one can use pre-built ones from Puppet Forge or create their own ones, further in this document it is explained each of the modules within this repository and the use of it within the Mont-Blanc project.

Modules
=======

* **admin_tools**: This module is used to have all the tools needed by the administrators of the machine, it has a defined sub-module that is used to grant administrative power to a user
* **applications**: This module adds all the applications at once with the default configuration
* **apt**: This modules ensures that apt-get update is executed when needed, this means, when it is the first time that the machine is booted, and everytime that the apt cache is one week old
* **atlas**: Used to install ATLAS library, it acepts the machine definitions file, so it does not need to discover all the architecture
* **boost**: Install boost library
* **build_source**: See section [[Build source|build_source]]
* **clBLAS**: Install the AMD clBLAS libraries
* **clFFT**: Install the fft library from AMD
* **environment_modules**: See section [[Environment modules|environment_modules]]
* **extrae**: Used to install extrae tool with all the optional dependencies
* **fftw**: It install fftw single and double precision libraries
* **ganglia**: Gets the system ready to be monitorized using ganglia
* **gnu_compiler**: Installs all the gnu compiler suite, that includes gcc, gfortran and g++
* **hdf5**: Used to install hdf5 library, a library to have parallel output of the files
* **java**: Installs the last jdk available
* **lapack**: Used to install the lapack library
* **ldap**: Used to authenticate against the provided ldap server
* **lustre**: Used to define any lustre mount points needed, be careful as it only defines mount points, it does not install any lustre software, so you shall have all the needed software to do so before using this module 
* **mali**: Install the necessary OpenCL headers and grants the correct permissions on the mali GPU at the Mont-Blanc prototype
* **mpich**: Used to install the mpich library
* **nagios**: Prepares the system for the nagios monitoring
* **nfs**: Used to define the nfs mount points as well as installing all the needed packages to do so
* **ntp**: This module is used to install a ntp daemon querying against the given servers
* **ompss**: This module is used to install ompss(composed by nanox and mercurium)
* **opengl**: This module install opengl libraries and headers
* **openmpi**: This module install openmpi library
* **papi**: Installs papi software
* **perf**: Installs perf software when given the source code of the kernel
* **petsc**: Installs petsc libraries
* **power_monitor**: Installs a daemon to read the temperature of the system and report it to a given server
* **puppet**: Ensures that puppet stays correctly install and upgraded as well as defining it to run periodically
* **scalasca**: Installs scalasca libraries
* **slurm_client**: It installs the slurm client and configures it
* **stdlib**: Standard library of puppet