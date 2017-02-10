Ouistiti - Small HTTP server
============================

The main goal of Ouistiti is a very small HTTP server to be embedded into
very small devices.

 all features statically linked:   47ko
 with the features as modules: 33ko
 in embedded configuration:    29ko

libhttpserver
=============

Ouistiti is build over the libhttpserver library. This library is an
external project and may be use into other projects.

The project is available on github

    https://github.com/mchalain/libhttpserver

Dependencies
============

Ouistiti is written to be build on a maximum of system. The code is 
C standard, the threads may be disabled and the configuration may be
loaded from memory.

For an optimal featured solution, Ouistiti needs:
 * pthread library
 * libconfig library

Some modules need external libraries:
 * mbedtls library

The memory allocation is dynamic, but the functions "calloc" and "free" are
inside macros, to allow the specific implementation.

Platforms support
=================

The first version ran on Linux and Windows.
Currently only the Linux version is tested.


