### Fedora 22+ install

    sudo dnf install libsodium qt5-qtsvg python3-qt5 qt5-qttools \
    qt5-qttools-devel python3-qt5-devel qtchooser

    sudo ln -s /usr/bin/lrelease-qt5 /usr/bin/lrelease

Then go step 3.

### Ubuntu 14.04+ install

Apply to Cutecoin version 0.10+
 
 - You need python3 installed
 - Use pip3 not pip

**1. Install python3 dependencies**

    sudo apt-get install python3-pyqt5 python3-pyqt5.qtsvg \
    pyqt5-dev-tools qttools5-dev-tools python3-notify2

    # only if pip3 is already installed…
    sudo apt-get remove python3-pip 

    # get latest version of pip3 to work with latest version of requests...
    wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
    sudo python3 get-pip.py

**2. Download and install pre-build Debian packages of libsodium for Ubuntu**

64 bits:

      wget http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsodium/libsodium13_1.0.1-1_amd64.deb
      sudo dpkg -i libsodium13_1.0.1-1_amd64.deb

32 bits:

     wget http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsodium/libsodium13_1.0.1-1_i386.deb
     sudo dpkg -i libsodium13_1.0.1-1_i386.deb

**3. Install python packages:**
    
    sudo pip3 install --upgrade base58 pylibscrypt libnacl requests quamash notify2 aiohttp
    sudo pip3 install git+https://github.com/Insoleet/pretenders.git@develop

**4. Run python in root and import the libnacl lib to build it:**

    sudo python3

    >> from libnacl.sign import Signer

**5. Download CuteCoin**

    git clone https://github.com/ucoin-io/cutecoin

or from this link

    https://github.com/ucoin-io/cutecoin/archive/master.zip

**6. Configure your PYTHONPATH environment variable**

    export PYTHONPATH=${PYTHONPATH}:/YOUR_CUTECOIN_INSTALL_PATH/src:/YOUR_CUTECOIN_INSTALL_PATH/lib

Add this line into your `~/.bashrc` to save it.

**7. Run Cutecoin ressources generator**

    python3 gen_resources.py 

**8. Run Cutecoin translations generator**

    python3 gen_translations.py

**9. Run Cutecoin**

    python3 src/cutecoin/main.py
