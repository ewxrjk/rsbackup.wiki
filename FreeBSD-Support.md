Although I run rsbackup on a Linux server I do try to keep it working on FreeBSD. You will need to install Boost.

## FreeBSD 10

> pkg install devel/boost-libs

You will also need to use a C++11-capable compiler:

> ./configure CXX=clang++

## Other releases

Contributions welcome via an issue or [http://www.chiark.greenend.org.uk/mailman/listinfo/sgo-software-discuss](sgo-software-discuss).
