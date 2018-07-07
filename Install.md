# Install
Currently only compiles under Unix.
### Debian/Ubuntu linux:

Install PHPCPP following instructions here: http://www.php-cpp.com/documentation/install

    sudo make install


### Raspberry PI/raspbian

    On older versions than 9.0 (Debian stretch):
    if possible, upgrade to 9.0. otherwise install PHP7 packagers  with dotdeb repository or manually.

    sudo apt-get install php7.0-device
    git clone https://github.com/CopernicaMarketingSoftware/PHP-CPP.git
    cd PHP-CPP
    make
    sudo make install

    cd ..
    git clone https://github.com/paragi/PHP-IO.git
    cd PHP-IO
    make
    sudo make install

# Functions: