### Install cx_freeze to build your own binaries

##### Debian-likes
Install python3 dependencies

    sudo apt-get install python3-dev
    sudo apt-get install libssl-dev

Install cx_freeze source

    sudo apt-get install dpkg-dev

    mkdir cx-freeze; cd cx-freeze; apt-get source cx-freeze

##### Fedora and other ditros
[Download latest cx_freeze sources](http://sourceforge.net/projects/cx-freeze/files/latest/download). Extract tarball:

    cd ~/Download
    tar -zxcf cx_Freeze-4.3.3.tar.gz
    cd cx_Freeze-4.3.3

#### Build and install cx_freeze…

    sudo python3 setup.py build
    sudo python3 setup.py install

The installed command is `cxfreeze`

*If a problem occur during the build, edit `setup.py` and change the line*

        if not vars.get("Py_ENABLE_SHARED", 0):

*to*

       If True:

------

#### Build CuteCoin binary
In cutecoin folder:

    python3 setup.py build_exe
    
The binary executable command cutecoin should be in the `build` folder.

Example:

    build/exe.linux-i686-3.4/cutecoin