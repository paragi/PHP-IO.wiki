# Install
Currently only compiles under Unix.
### Debian/Ubuntu linux:

    sudo apt-get install php7.0-device
    git clone git clone https://github.com/paragi/PHP-IO
    cd PHP-IO/PHP-CPP
    make clean
    make
    cd ..
    make
    sudo make install


### Raspberry PI/raspbian

    On older versions than 9.0 (Debian stretch):
    if possible, upgrade to 9.0. otherwise install PHP7 packagers  with dotdeb repository or manually.

    sudo apt-get install php7.0-device
    git clone git clone https://github.com/paragi/PHP-IO
    cd PHP-IO/PHP-CPP
    make clean
    make
    cd ..
    make
    sudo make install


# Functions: