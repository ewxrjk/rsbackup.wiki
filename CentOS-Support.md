CentOS's default compiler is too old and buggy, so you must use a newer one. I did a test build in a container as follows:

    $ docker run -it centos:7.6.1810
    [root@f9b39d615fda /]# yum install -y centos-release-scl
    [root@f9b39d615fda /]# yum install -y git autoconf automake sqlite-devel cairomm-devel pangomm-devel make boost-devel devtoolset-7 python3-pip python3-devel
    [root@f9b39d615fda /]# . /opt/rh/devtoolset-7/enable
    [root@f9b39d615fda /]# pip3 install xattr
    [root@f9b39d615fda /]# git clone https://github.com/ewxrjk/rsbackup.git
    [...]
    [root@f9b39d615fda /]# cd rsbackup/
    [root@f9b39d615fda rsbackup]# make
    [...]
    [root@f9b39d615fda rsbackup]# make check
    [...]

See https://github.com/ewxrjk/rsbackup/tree/master/docker for Docker configurations that build (or have in the past built) rsbackup.