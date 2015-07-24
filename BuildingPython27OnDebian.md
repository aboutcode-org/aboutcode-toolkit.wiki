Older Debian and Ubuntu versions (such as Ubuntu 10) do not have Python 2.7 installed by default.

To install follow these instructions carefully:

`sudo apt-get update`

then :

`sudo apt-get install build-essential zlib1g-dev libsqlite3-dev libexpat-dev libncurses-dev libssl-dev wget`

Download the latest Python 2.7 source archive such as with:

`wget https://www.python.org/ftp/python/2.7.10/Python-2.7.10.tgz`

Then build and install this way:
```
tar -xf Python-2.7.10.tgz
cd Python-2.7.10
./configure --prefix=/usr/local --enable-shared --enable-unicode=ucs4
make
sudo make altinstall
sudo ldconfig /usr/local/lib
```