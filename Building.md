The following instructions are for building distribution packages from
ETCE source. The python-etce git repository *master* branch always contains
the latest release.  Older versions will be available as tags. Use the
*develop* branch for access to the latest non-stable source.

Also, the
[etce-emane-wrappers](https://github.com/adjacentlink/etce-wrappers-emane)
repository contains example Wrappers for several EMANE, OpenTestPont and Linux
applications. These provide essential out-of-the-box ETCE functionality.

The ETCE tools look for Wrappers in the default location `/opt/etce/wrappers`,
but see the description for `WRAPPER_DIRECTORY` in [[etce.conf]].

To install wrappers:

```
sudo mkdir -p /opt/etce

cd /opt/etce
sudo git clone https://github.com/adjacentlink/etce-wrappers-emane wrappers
```


## Centos 7

```
sudo yum install automake autotools libtool make rpm-build python-setuptools epel-release

git clone https://github.com/adjacentlink/python-etce
cd python-etce
./autogen.sh
./configure
make rpm
sudo yum install dist/python-etce-0.1.1-1.noarch.rpm
```

## Fedora 27

```
sudo dnf -y install libtool automake autoconf rpm-build python2-setuptools

git clone https://github.com/adjacentlink/python-etce
cd python-etce
./autogen.sh
./configure
make rpm
sudo dnf install dist/python-etce-0.1.1-1.noarch.rpm
```

## Ubuntu 14.04

```
sudo apt-get install libtool autoconf automake debhelper python-setuptools python-stdeb

git clone https://github.com/adjacentlink/python-etce
cd python-etce
./autogen.sh
./configure
make deb
sudo dpkg -i deb_dist/python-etce_1.0.1-1_all.deb
sudo apt-get install -f
```

## Ubuntu 16.04

```
sudo apt-get install libtool autoconf automake debhelper python-setuptools python-stdeb

git clone https://github.com/adjacentlink/python-etce
cd python-etce
./autogen.sh
./configure
make deb
sudo dpkg -i deb_dist/python-etce_1.0.1-1_all.deb
sudo apt-get install -f
```
