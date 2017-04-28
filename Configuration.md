The configuration file is a structure of object and variables:

```
user="ouistiti";
pid-file="/var/run/ouistiti.pid"
servers=({
		hostname = "www.ouistiti.net";
		port = 80;
		keepalivetimeout = 20;
		version="HTTP11";
		maxclients=50;
});
```

> **_user_** : the name of the user running the application. If nothing is defined, the application will quit immediately.  
> **_pid-file_** : the file path to store the pid of the application during the run. If it is defined, it is impossible to start two instances of **ouistiti**.  
> **_log-file_** : the file path to store the error and warning information of **ouistiti**.  
> **_servers_** : a server is an socket which listen a port on one or several interfaces. Then it is possible to describe several **servers** as a list of server. The list begins and ends with a bracket and contains structures separated by a comma.  
>> (
>>> **_hostname_** : the value returned by the server as HOST into the responses.  
>>> **_port_** the port number to listen.  
>>> **_keepalivetimeout_** : the duration of a connection in keep alive mode. This option enables the keep alive mode too.  
>>> **_version_** : the higher version of the protocol that the server may interpret. The values available are :  
>>>   "HTTP09" : the simple version of the protocol  
>>>   "HTTP10" : enables the header management  
>>>   "HTTP11" : enables HTTP 1.1 with connection "keep alive"  
>>>   "HTTP11PIPE" : enables the support of the pipeline of the request.  
>>> **_chunksize_** : the data size treated by server. For security reason each element of a message (request or response) may contain as more a number of _chunksize_ (uri: 2, headers: 4, content: 10). The number of chunks for the content is limited for some modules, but for a large number of modules, each chunk is send before the treatment of another one. The default size is 64 bytes.  
>>> **_maxclients_** : the maximum number of clients allowed on a server. The default value is 10.
>>> 
>>> **_mbedtls_** : the structure which contains SSL information for HTTPS server.
>>>> **_pers_**  
>>>> **_crtfile_**  
>>>> **_pemfile_**  
>>>> **_cachain_**  
>>>> **_dhmfile_**  
>>>
>>> **_static_file_** : the structure which defines the feature of the files delivery.
>>>> **_docroot_** : the root directory of the files.  
>>>> **_accepted_ext_** : the list of file extensions allowed to transfer like ".html,.htm,.xhtml,.css,.js". The wildcard "*" is allowed to transfer all types of file.  
>>>> **_ignored_ext_** : the list of file extensions disallow to transfer even if the wildcard is present into the **accepted_ext**.  
>>>> **_transfer_type_** : the type of transfer allowed. It is possible to increase the performance with some transfer type. The value available is "sendfile", which is NOT allowed for HTTPS connection.
>>>
>>> **_cgi_** : the structure  which defines the feature of the scripts gateway.
>>>> **_docroot_** : the root directory of the scripts.  
>>>> **_accepted_ext_** : the list of script extensions allowed to transfer like ".cgi,.sh". The wildcard "*" is allowed to transfer all types of scripts.  
>>>> **_ignored_ext_** : the list of file extensions disallow to transfer even if the wildcard is present into the **accepted_ext**.  
>>>> **_env_** : the list of environment variables to set to the CGI.  
>>>
>>> **_auth_** : the structure which defines the feature of the authentication.  
>>>> **_type_** : the type of the authentication, the value may be "Basic" or "Digest".  
>>>> **_realm_** : the realm to use during the challenge.  
>>>> **_opaque_** : the opaque value during Digest challenge (AUTHN_DIGEST build option)  
>>>> **_user_** : the login name. (AUTHZ_SIMPLE build option)  
>>>> **_passwd_** : the password. (AUTHN_SIMPLE build option)  
>>>
>>> **_vhosts_** : the list of virtual host to manage on the server connection.
>>>> (
>>>>> **_hostname_** : the name to manage into the "HOST" of the request.  
>>>>> **_static_file_** the structure which defines the feature of the files delivery (see below).  
>>>>> **_cgi_** : the structure  which defines the feature of the scripts gateway (see below).  
>>>>> **_auth_** : the structure which defines the feature of the authentication (see below).  
>>>>
>>>> )  
>>>
>>> )  