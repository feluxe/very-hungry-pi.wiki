
# Install Python3.6 from source on a Raspberry Pi / Raspbian

## Prerequisite packages:

    $ sudo apt-get install build-essential checkinstall
    $ sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev


## Compile source:

NOTICE: Replace the version num with the one you need.

    $ wget https://www.python.org/ftp/python/3.6.2/Python-3.6.2.tgz
    $ tar xzvf Python-3.6.2.tgz
    $ cd Python-3.6.2/
    $ ./configure
    $ make
    $ sudo make install

