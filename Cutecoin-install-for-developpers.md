### Fedora 22+ install

    sudo dnf install libsodium qt5-qtsvg install python3-qt5 qt5-qttools \
    qt5-qttools-devel python3-qt5-devel notify-python qtchooser

Go to step 3.

### Ubuntu 14.04+ install

Apply to Cutecoin version 0.10+
 
 - You need python3 installed
 - Use pip3 not pip

**1. Install python3 dependencies**

    sudo apt-get install python3-pyqt5
    sudo apt-get install python3-pyqt5.qtsvg
    sudo apt-get install pyqt5-dev-tools
    sudo apt-get install qttools5-dev-tools
    sudo apt-get install python3-notify2

    # only if pip3 is already installed...
    sudo apt-get remove python3-pip 

    # get latest version of pip3 to work with latest version of requests...
    wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
    sudo python3 get-pip.py

**2. Download and install pre-build debian packages of libsodium for Ubuntu**

64 bits :

      wget http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsodium/libsodium13_1.0.1-1_amd64.deb
      sudo dpkg -i libsodium13_1.0.1-1_amd64.deb

32 bits :

     wget http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsodium/libsodium13_1.0.1-1_i386.deb
     sudo dpkg -i libsodium13_1.0.1-1_i386.deb

**3. Install python packages :**
    
    sudo pip3 install base58
    sudo pip3 install pylibscrypt
    sudo pip3 install libnacl
    sudo pip3 install requests --upgrade

**4. Run python in root and import the libnacl lib to build it :**

    sudo python3

    >> from libnacl.sign import Signer

**5. Install cutecoin repository**

    git clone https://github.com/ucoin-io/cutecoin

or download from this link

    https://github.com/ucoin-io/cutecoin/archive/master.zip

**6. Configure your PYTHONPATH environment variable**

    export PYTHONPATH=${PYTHONPATH}:/YOUR_CUTECOIN_INSTALL_PATH/src:/YOUR_CUTECOIN_INSTALL_PATH/lib

**7. Run cutecoin ressources generator**

    python3 gen_resources.py 

**8. Run cutecoin translations generator**

    python3 gen_translations.py

**9. Run cutecoin**

    python3 src/cutecoin/main.py
