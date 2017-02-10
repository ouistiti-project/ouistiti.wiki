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

