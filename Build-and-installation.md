# Dependences
The first step is to add the libhttpserver source tree  
> git clone https://github.com/ouistiti-project/libhttpserver

and the libb64 source tree for authentication modules.  
> git clone https://github.com/ouistiti-project/libb64

# Configuration
**_read the installation chapter about the destination directories_**
## dynamic configuration
The "configure" script allows to set the configuration with different options. It is possible to display the options list with "--help".  
Example:

    ./configure --prefix=/usr --libdir=/usr/lib64/ouistiti --sysconfdir=/etc

## configuration file
It is possible to rename the "default.config" file to "config", and edit the new file to change the options.  
The list of options is:  
 * DEBUG : allow more debug traces and add debugger symbols.  
 * STATIC_CONFIG : use the configuration defined into the src/config.h file.  
 * FILE_CONFIG : use the ouistiti.conf file for the configuration.  
 * VTHREAD : enable the multithreading into the server.  
 * VTHREAD_TYPE : take a value like [fork|pthread|windows] to specify how to manage threads.  
 * STATIC : build the application and the modules into one binary file.  
 * DYNAMIC :  allow to load dynamicly the modules.  
 * MAX_SERVERS : allow to choice the number of servers and virtual hosts to manage.  
 * MBEDTLS : build the SSL/TLS support with mbedtls.  
 * CGI : build the CGI/1.1 support.  
 * STATIC_FILE : build the delivery of static files.  
 * SENDFILE : build the extension of STATIC_FILE to increase the speed.  
 * AUTH : build the support of the authentication.  
 * AUTHN_BASIC : add a Basic challenge method for AUTH.  
 * AUTHN_DIGEST : add a Digest challenge method for AUTH.  
 * AUTHZ_SIMPLE : add simple user/password configuration.
 * VHOSTS : build virtual hosting's extension.

# Build
The compilation is done with make and accept configuration in command line.

    make DEBUG=y

# Installation
The default installation will copy the library into /usr/local/lib/ directory,
and binary into /usr/local/bin with the default configuration.  
This installation may be worst because ouistiti uses a lot of libraries for its own usage. **It is recommended to change the libraries destination** to a specific directory. That must be done during the configuration.

The root path may be changed during the project installation:

    make DESTDIR=~/packages/ouistiti install
