# Compiling sixtysocks

## Getting the code

You'll need to clone the following repos:

` git clone https://github.com/45G/libsocks6msg.git`

 `git clone https://github.com/45G/libsocks6util.git`

 `git clone https://github.com/vlolteanu/wolfssl.git -b linuxcentric`

 `git clone https://github.com/45G/sixtysocks.git`

## Building libsocks6msg
Simply run:

`qmake`

`make`

Optionally, you can install the library into /usr/local:

`sudo make install`

## Building libsocks6util

libsocks6util depends on the headers from libsocks6mgs. If you haven't installed it, edit socks6util.pro and adjust the include path:

`INCLUDEPATH += <path to parent of libsocks6msg>`

## Building WolfSSL

`./configure --enable-dtls --enable-tls13 --enable-writedup --enable-session-ticket --enable-earlydata --enable-bigcache --enable-fasthugemath --enable-opensslextra --enable-staticmemory --prefix=/usr/local`

`make`

Optionally, you can also install it into /usr/local:

`sudo make install`

## Building sixtysocks

In case you haven't installed its dependencies, you will have to edit sixtysocks.pro, so that the headers and libraries become available:

`INCLUDEPATH += <path to where you cloned your repos>`

`INCLUDEPATH += <path to where you cloned your repos>/wolfssl`

`LIBS += -L<path to libsocks6msg>`

`LIBS += -L<path to libsocks6util>`

`LIBS += -L<path to wolfssl>/src/.libs/`


Finally, run:

`qmake`

`make`