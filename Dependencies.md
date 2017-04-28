Ouistiti is written to be build on a maximum of system. The code is 
C standard, the threads may be disabled and the configuration may be
loaded from memory.

For an optimal featured solution, Ouistiti needs:
 * pthread library
 * [libconfig](http://www.hyperrealm.com/libconfig/) library

Some modules need external libraries:  
 * [mbedtls](https://tls.mbed.org/) library
 * [libb64](http://libb64.sourceforge.net/) library (as a git submodule)

 (optionals)  
 * [md5-c](http://userpages.umbc.edu/~mabzug1/cs/md5/md5-c-100.tar.gz) library
 * [libmd5-rfc](https://sourceforge.net/projects/libmd5-rfc/) library

The memory allocation is dynamic, but the functions "calloc" and "free" are
inside macros, to allow the specific implementation.

