The directions below walk through the steps to build and install ETCE
and set up SSH for use.


## Building and Installing

ETCE can be built as an RPM or DEB from the
[python-etce](https://github.com/adjacentlink/python-etce) project.
The *master* branch always contains the latest release.  Older
versions are available as tags. Use the *develop* branch to access the
latest non-stable source.

===


### Centos 7

```
$> sudo yum install automake autotools libtool make rpm-build python-setuptools epel-release

$> git clone https://github.com/adjacentlink/python-etce
$> cd python-etce
$> ./autogen.sh
$> ./configure
$> make rpm
$> sudo yum install dist/python-etce-*.rpm
```

### Fedora 29

```
$> sudo dnf -y install libtool automake autoconf rpm-build python2-setuptools

$> git clone https://github.com/adjacentlink/python-etce
$> cd python-etce
$> ./autogen.sh
$> ./configure
$> make rpm
$> sudo dnf install dist/python-etce-*.rpm
```


### Ubuntu 16.04

```
$> sudo apt-get install libtool autoconf automake debhelper python-setuptools python-stdeb

$> git clone https://github.com/adjacentlink/python-etce
$> cd python-etce
$> ./autogen.sh
$> ./configure
$> make deb
$> sudo dpkg -i deb_dist/python-etce_*.deb
$> sudo apt-get install -f
```


### Ubuntu 18.04

```
$> sudo apt-get install libtool autoconf automake debhelper python-setuptools python-stdeb

$> git clone https://github.com/adjacentlink/python-etce
$> cd python-etce
$> ./autogen.sh
$> ./configure
$> make deb
$> sudo dpkg -i deb_dist/python-etce_*.deb
$> sudo apt-get install -f
```


## SSH Configuration

ETCE connects to worker nodes via SSH using public key authentication.
ETCE uses [Paramiko](http://www.paramiko.org/), a Python interface to
SSH, to implement the client side of SSH connections.


### Generate a Key

```
$> ssh-keygen -b 4096 -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/user/.ssh/id_rsa): /home/user/.ssh/your_key_name
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/user/.ssh/your_key_name.
Your public key has been saved in /home/user/.ssh/your_key_name.pub.
The key fingerprint is:
SHA256:9JFmGq+mv9qzW+g/bYPI/0TdTM2zsm9TQffkPgniN8o user@noggin
The key's randomart image is:
+---[RSA 4096]----+
|                 |
|           .   o+|
|        o =   .+*|
|       . B o o ==|
|        S + o.oo=|
|         o o oooo|
|       .+.oo+.. o|
|       =+.oE+ .o |
|      ooBBo+.....|
+----[SHA256]-----+

$> ls -1 /home/user/.ssh/your_key_name*
/home/user/.ssh/your_key_name
/home/user/.ssh/your_key_name.pub
```

```
$> cat /home/user/.ssh/your_key_name.pub >> /home/user/.ssh/authorized_keys
$> sudo su -
$> cat /home/user/.ssh/your_key_name.pub >> /root/.ssh/authorized_keys
```

### SSH Config

The `etce-test` application accepts an `sshkey` argument to specify
the key to use when running tests. This can quickly become
tedious. Adding a default `Host` stanza at the end of your
~/.ssh/config file will eliminate the need to manually specify your
key:

```
Host *
  HashKnownHosts no
  HostKeyAlgorithms ssh-rsa
  PreferredAuthentications publickey
  IdentityFile /home/user/.ssh/your_key_name
```


### Known Hosts

