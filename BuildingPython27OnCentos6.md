Older Centos and RHEL versions (such as Centos 6) do not have Python 2.7 installed by default.

To install follow these instructions carefully:

`sudo yum -y update`

then :

`sudo yum groupinstall -y development`

or if this fails:

`sudo yum groupinstall -y 'development tools'`

Install the required dependencies for Python:

`sudo yum install -y zlib-dev openssl-devel sqlite-devel bzip2-devel ncurses-devel`

Download the latest Python 2.7 source archive such as with:

`wget https://www.python.org/ftp/python/2.7.10/Python-2.7.10.tgz`

Then build and install this way:
```
tar -xf Python-2.7.10.tgz
cd Python-2.7.10
./configure --prefix=/usr/local --enable-shared --enable-unicode=ucs4
make
sudo make altinstall
```


For some background on why to install this way see:
https://github.com/pombredanne/h2o-2/wiki/Installing-python-2.7-on-centos-6.3.-Follow-this-sequence-exactly-for-centos-machine-only

and:
https://www.digitalocean.com/community/tutorials/how-to-set-up-python-2-7-6-and-3-3-3-on-centos-6-4
