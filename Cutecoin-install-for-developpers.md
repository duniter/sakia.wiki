### Windows install

 * Download and install [vcredist2013](https://www.microsoft.com/fr-fr/download/details.aspx?id=40784)
 * Download and install [Miniconda](http://conda.pydata.org/miniconda.html).
 * Open Conda console then : `conda update --yes conda`
 * Restart Conda console then : 

```
conda config --add channels inso/channel/cutecoin
conda config --add channels pyzo
conda create -n cutecoin-env python=3.4 cx_freeze pyqt5 libsodium=1.0.3
activate cutecoin-env
pip install pylibscrypt
pip install libnacl
pip install base58
pip install git+https://github.com/Insoleet/quamash.git@sockets_only
pip install git+https://github.com/ucoin-io/ucoin-python-api.git@refactor
pip install aiohttp
pip install pretenders
```
 * To run cutecoin, you have to export the following variable in your conda console : 

```
SET QT_QPA_PLATFORM_PLUGIN_PATH[Path to miniconda]\\envs\\cutecoin-env\\Scripts\\plugins
SET PYTHONPATH=[Path to cutecoin dir]\\src;[Path to cutecoin dir]\\lib;%PYTHONPATH%
```


### Fedora 22+ install

    sudo dnf install libsodium qt5-qtsvg python3-qt5 qt5-qttools \
    qt5-qttools-devel python3-qt5-devel qtchooser

    sudo ln -s /usr/bin/lrelease-qt5 /usr/bin/lrelease

Then go step 3.

### Ubuntu 14.04+ install

Apply to Cutecoin version 0.10+
 
 - You need python3 installed
 - Use pip3 not pip

##### 1. Install python3 dependencies

    sudo apt-get install python3-pyqt5 python3-pyqt5.qtsvg \
    pyqt5-dev-tools qttools5-dev-tools python3-notify2

    # only if pip3 is already installed…
    sudo apt-get remove python3-pip 

    # get latest version of pip3 to work with latest version of requests...
    wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
    sudo python3 get-pip.py

##### 2. Download and install pre-build Debian packages of libsodium for Ubuntu

64 bits:

      wget http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsodium/libsodium13_1.0.1-1_amd64.deb
      sudo dpkg -i libsodium13_1.0.1-1_amd64.deb

32 bits:

     wget http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsodium/libsodium13_1.0.1-1_i386.deb
     sudo dpkg -i libsodium13_1.0.1-1_i386.deb

##### 3. Install python packages:
    
    sudo pip3 install --upgrade base58 pylibscrypt libnacl requests quamash notify2 aiohttp
    sudo pip3 install git+https://github.com/Insoleet/pretenders.git@develop

Pour la version 0.11 :

    sudo pip3 install git+https://github.com/ucoin-io/ucoin-python-api.git


##### 4. Run python in root and import the libnacl lib to build it:

    sudo python3

    >> from libnacl.sign import Signer

##### 5. Download CuteCoin

    git clone https://github.com/ucoin-io/cutecoin

or from this link

    https://github.com/ucoin-io/cutecoin/archive/master.zip

##### 6. Go to dev branch
```bash
cd cutecoin && git checkout dev
```

##### 7. Configure your PYTHONPATH environment variable
```bash
export PYTHONPATH=${PYTHONPATH}:/YOUR_CUTECOIN_INSTALL_PATH/src:/YOUR_CUTECOIN_INSTALL_PATH/lib
```

Add this line within your Shell config file to save it. For Bash user: `~/.bashrc`.

##### 8. Run Cutecoin ressources generator

    python3 gen_resources.py 

##### 9. Run Cutecoin translations generator

    python3 gen_translations.py

##### 10. Run Cutecoin

    python3 src/cutecoin/main.py

#### Tips
You could find cache repositories on Unix at `~/.conf/cutecoin` and on Windows at `%APPDATA%\cutecoin`.
