**Install cx_freeze to build your own binaries**

Install python3 dependencies

    sudo apt-get install python3-dev
    sudo apt-get install libssl-dev

Install cx_freeze source

    sudo apt-get install dpkg-dev

    mkdir cx-freeze; cd cx-freeze; apt-get source cx-freeze

Build and install...

    python3 setup.py build
    sudo python3 setup.py install

The installed command is `cxfreeze`

*If a problem occur during the build, edit `setup.py` and change the line*

        if not vars.get("Py_ENABLE_SHARED", 0):

*to*

       If True:

------

In the cutecoin folder : 

    python3 setup.py build_exe
    
The binary executable command cutecoin should be in the `build` folder.

Example : 

    build/exe.linux-i686-3.4/cutecoin