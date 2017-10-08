
Installing a new Version of Python (next to the main one) on a Raspberry Pi is as simple as this:

### Install Prerequisite Packages:

    $ sudo apt-get install build-essential checkinstall
    $ sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev


### Compile Source and Install:

NOTICE: Replace the version num with the one you need.

    $ wget https://www.python.org/ftp/python/3.6.2/Python-3.6.2.tgz
    $ tar xzvf Python-3.6.2.tgz
    $ cd Python-3.6.2/
    $ ./configure
    $ make
    $ sudo make install

You should now be able to access the new version from your terminal like with this command `python3.6`. Pip should be available via this command `pip3.6`.
