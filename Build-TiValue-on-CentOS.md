### Prepare build environment

1. CentOS 7 64-bit

2. Install g++ and qmake using the following command:

    `sudo yum install cmake gcc-c++ qt-devel`
 
3. Install below libraries using the following command:

    `sudo yum install python-devel bzip2-devel openssl-devel`

4. Download the source code of boost1.57.0 and build it:

   `wget http://sourceforge.net/projects/boost/files/boost/1.57.0/boost_1_57_0.tar.gz`

   `tar -zxvf boost_1_57_0.tar.gz`

   `cd boost_1_57_0/`

   `./bootstrap.sh --prefix=/root/boost`

   `./b2 install`

5. Go to the source code directory TiValue, and create the directory _lib_: 

   `mkdir lib`

6. Download the libraries for CentOS platform [lib_centos.zip](http://t.top/file/lib_centos.zip) and extract all *.a files into the directory _lib_

### Build source code

 Using the following commands:

  ` /usr/lib64/qt4/bin/qmake -spec /usr/lib64/qt4/mkspecs/linux-g++ tichain_centos.pro`

   Then a file Makefile will have been generated in the current directory.

   `make`

   Once the build has completed successfully, a usable installation tiValue will have been produced in the current directory. 