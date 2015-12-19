Although I run rsbackup on a Linux server I do try to keep it working on FreeBSD. You will need to install Boost.

## FreeBSD 10

### rsbackup 3.0

    pkg install boost-libs
    ./configure CXX=clang++

### rsbackup 4.0 (forthcoming)

    pkg install boost-libs cairomm pangomm
    ./configure CXX=clang++

## Other releases

Contributions welcome via an issue or [http://www.chiark.greenend.org.uk/mailman/listinfo/sgo-software-discuss](sgo-software-discuss).
