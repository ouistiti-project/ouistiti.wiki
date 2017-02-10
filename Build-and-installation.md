The first step is to add the libhttpserver source tree.

    git clone https://github.com/mchalain/libhttpserver

The project configuration may be done with the "config" file edition
(a "default.config" file is available). Or it may be done with "configure"
script.

    ./configure --prefix=/usr --libdir=/usr/lib64/ouistiti --sysconfdir=/etc

The compilation is done with make and accept configuration in command line.

    make DEBUG=y

The installation will copy the library into /usr/local/lib/ directory,
and binary into /usr/local/bin with the default configuration. The paths
may be changed during the project configuration (see below)

    make DESTDIR=~/packages/ouistiti install
