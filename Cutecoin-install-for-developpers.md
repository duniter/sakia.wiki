### Windows install

 * Download and install [vcredist2013](https://www.microsoft.com/fr-fr/download/details.aspx?id=40784)
 * Download and install [Miniconda](http://conda.pydata.org/miniconda.html).
 * Download and install [Git](https://git-scm.com/) and add the binaries path to your `PATH` variable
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
pip install aiohttp
pip install git+https://github.com/Insoleet/quamash.git@sockets_only
pip install jsonschema
pip install git+https://github.com/ucoin-io/ucoin-python-api.git
pip install pretenders
```
 * To run cutecoin, you have to export the following variable in your conda console : 

```
SET QT_QPA_PLATFORM_PLUGIN_PATH[Path to miniconda]\\envs\\cutecoin-env\\Scripts\\plugins
SET PYTHONPATH=[Path to cutecoin dir]\\src;%PYTHONPATH%
```

 * Then : 
```
    python gen_resources.py 
    python gen_translations.py
    python src/cutecoin/main.py
```

### Pyenv install
#### System dependencies
##### Fedora
    sudo dnf install libsodium qt5-qtsvg python3-qt5 qt5-qttools \
    qt5-qttools-devel python3-qt5-devel qtchooser python3-jsonschema

    sudo ln -s /usr/bin/lrelease-qt5 /usr/bin/lrelease

##### Ubuntu 14.04+ install

    sudo apt-get install curl qt5-qmake qtbase5-dev qttools5-dev-tools libqt5svg5-dev libdbus-1-dev libdbus-glib-1-dev autoconf automake libtool

64 bits:

      wget http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsodium/libsodium13_1.0.1-1_amd64.deb
      sudo dpkg -i libsodium13_1.0.1-1_amd64.deb

32 bits:

     wget http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsodium/libsodium13_1.0.1-1_i386.deb
     sudo dpkg -i libsodium13_1.0.1-1_i386.deb

#### Install pyenv on your home:
```bash
curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
```
* On Fedora
```bash
sudo dnf install openssl-devel zfstream-devel readline-devel sqlite-devel gcc-c++ \
qt5-qtbase-devel qt5-qtsvg-devel
```

Restart your shell then prepare your virtualenv: 

On GNU/Linux: `PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install 3.4.3`  
On MacOS: `env PYTHON_CONFIGURE_OPTS="--enable-framework" pyenv install 3.4.3`

Add in `~/.bash_profile`, in `~/.bashrc` on Fedora:
```bash
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv virtualenv-init -)"
eval "$(pyenv init -)"
export PYENV_ROOT="$HOME/.pyenv"
```
Restart your terminal.
Run:
```bash
pyenv shell 3.4.3
pyenv virtualenv cutecoin
```

#### Prepare pyqt dependencies: 

To download and extract sip 4.17: 

    wget http://sourceforge.net/projects/pyqt/files/sip/sip-4.17/sip-4.17.tar.gz
    tar xzf sip-4.17.tar.gz
    cd sip-4.17/
    pyenv activate cutecoin
    python configure.py
    make && make install
    pyenv rehash

To download and extract PyQt 5.5.1: 

    wget http://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.5.1/PyQt-gpl-5.5.1.tar.gz
    tar xzf PyQt-gpl-5.5.1.tar.gz
    cd PyQt-gpl-5.5.1/
    pyenv activate cutecoin

On Ubuntu 64bits: `python configure.py --qmake "/usr/lib/x86_64-linux-gnu/qt5/bin/qmake" --verbose`

On Ubuntu 32bits: `python configure.py --qmake "/usr/lib/i386-linux-gnu/qt5/bin/qmake" --verbose`

On Fedora: `python configure.py --qmake "/usr/bin/qmake-qt5" --verbose`  
Else: `python configure.py --verbose`

Check in the output that no error is present about PyQt5.QtSvg, PyQt5.QtWidget, PyQt5.QtGui and PyQt5.QtCore builds, then: 

    make && make install
    pyenv rehash

#### Build CuteCoin: 

##### Download CuteCoin

    git clone https://github.com/ucoin-io/cutecoin

##### Go to dev branch
```bash
cd cutecoin && git checkout dev
```

##### Configure your PYTHONPATH environment variable
```bash
export PYTHONPATH=${PYTHONPATH}:/YOUR_CUTECOIN_INSTALL_PATH/src:/YOUR_CUTECOIN_INSTALL_PATH/lib
```

To build cutecoin dependencies, go in cutecoin directory then : 
```
   pyenv activate cutecoin
   pip install -U git+https://github.com/posborne/dbus-python.git
   pip install --upgrade base58 pylibscrypt libnacl requests quamash notify2 aiohttp pretenders cx_Freeze jsonschema
   pip install git+https://github.com/ucoin-io/ucoin-python-api.git
   pyenv rehash
```

##### Run Cutecoin ressources generator

    python gen_resources.py 

##### Run Cutecoin translations generator

    python gen_translations.py

##### Run Cutecoin

    python src/cutecoin/main.py

##### Build Cutecoin

    python setup.py build
    cp ~/.pyenv/versions/3.4.3/lib/libpython3.4m.so.1.0 ./build/exe.linux-x86_64-3.4/



#### Tips
You could find cache repositories on Unix at `~/.conf/cutecoin` and on Windows at `%APPDATA%\cutecoin`.
