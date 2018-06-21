### Prepare build environment

1. Ubuntu 14.04 64-bit or Ubuntu 16.04 64-bit

2. Install g++ and qmake using the following command:

    `sudo apt-get install g++ qt4-qmake`
 
3. Install below libraries using the following command:

    `sudo apt-get install libboost-all-dev libssl-dev libminiupnpc-dev`

### Download source code

 Using the following commands:

    sudo wget https://github.com/tivalueproject/TiValue/archive/master.zip

    sudo apt-get install unzip

    sudo unzip master.zip

    sudo mv TiValue-master TiValue

4. Go to the source code directory _TiValue_, and create the directory _lib_: 

   `sudo mkdir lib`

5. Download dependent libraries, executing the following command:

   For Ubuntu 14.04, `sudo wget http://t.top/file/lib_ubuntu1404.zip`
   
   For Ubuntu 16.04, `sudo wget http://t.top/file/lib_ubuntu1604.zip`

   or using the zip package: 
   
   [lib_ubuntu1404.zip](http://t.top/file/lib_ubuntu1404.zip)

   [lib_ubuntu1604.zip](http://t.top/file/lib_ubuntu1604.zip)

6. Extract all *.a files in the lib_ubuntu1404.zip/lib_ubuntu1604.zip into the directory _lib_

    `sudo unzip lib_ubuntu1404.zip`    `sudo mv lib_ubuntu1404/* lib` or 

    `sudo unzip lib_ubuntu1604.zip`    `sudo mv lib_ubuntu1604/* lib`

### Build source code

 Using the following commands:

   `sudo qmake tichain.pro`

   Then a file Makefile will have been generated in the current directory.

   `sudo make`

   Once the build has completed successfully, a usable installation tiValue will have been produced in the current directory. 

### FAQ

**Q**:  qmake: could not find a Qt installation of ''

**A**:  You could check path to _qmake_ using `which qmake`

   Search where is _qmake-qt4_ using `which qmake-qt4`

   For example qmake-qt4 is in this path:  _/usr/bin/qmake-qt4_
   
   Create symbolic link:

   `sudo cd /usr/local/sbin/`

   `sudo ln -s /usr/bin/qmake-qt4 .`

   `sudo mv qmake-qt4 qmake`

**Q**:  make: command not found

**A**:  Install make using command

   `sudo apt-get install make`

