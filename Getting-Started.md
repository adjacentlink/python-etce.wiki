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
[etceuser@host]$ sudo yum install automake autotools libtool make rpm-build python-setuptools epel-release

[etceuser@host]$ git clone https://github.com/adjacentlink/python-etce
[etceuser@host]$ cd python-etce
[etceuser@host]$ ./autogen.sh
[etceuser@host]$ ./configure
[etceuser@host]$ make rpm
[etceuser@host]$ sudo yum install dist/python-etce-*.rpm
```

### Fedora 29

```
[etceuser@host]$ sudo dnf -y install libtool automake autoconf rpm-build python2-setuptools

[etceuser@host]$ git clone https://github.com/adjacentlink/python-etce
[etceuser@host]$ cd python-etce
[etceuser@host]$ ./autogen.sh
[etceuser@host]$ ./configure
[etceuser@host]$ make rpm
[etceuser@host]$ sudo dnf install dist/python-etce-*.rpm
```


### Ubuntu 16.04

```
[etceuser@host]$ sudo apt-get install libtool autoconf automake debhelper python-setuptools python-stdeb

[etceuser@host]$ git clone https://github.com/adjacentlink/python-etce
[etceuser@host]$ cd python-etce
[etceuser@host]$ ./autogen.sh
[etceuser@host]$ ./configure
[etceuser@host]$ make deb
[etceuser@host]$ sudo dpkg -i deb_dist/python-etce_*.deb
[etceuser@host]$ sudo apt-get install -f
```


### Ubuntu 18.04

```
[etceuser@host]$ sudo apt-get install libtool autoconf automake debhelper python-setuptools python-stdeb

[etceuser@host]$ git clone https://github.com/adjacentlink/python-etce
[etceuser@host]$ cd python-etce
[etceuser@host]$ ./autogen.sh
[etceuser@host]$ ./configure
[etceuser@host]$ make deb
[etceuser@host]$ sudo dpkg -i deb_dist/python-etce_*.deb
[etceuser@host]$ sudo apt-get install -f
```


## SSH Configuration

ETCE connects to worker nodes via SSH using public key authentication.
This section decribes the steps for configuring SSH to use with
ETCE - generating an SSH key and adding it to the set of authorized
keys for each server side user account that ETCE will use for running
tests. Consult the `ssh-keygen` and `sshd` man pages for detailed
information.

It's important to note - ETCE uses
[Paramiko](http://www.paramiko.org/), a Python interface to SSH, to
implement the client side of SSH connections. The Paramiko based
client is not identical to the `ssh` command line client and imposes
some restrictions. These are noted in the discussion below.


### Generate an RSA Public Key

ETCE requires an [RSA
key](https://github.com/paramiko/paramiko/issues/865) for
operation. Use `ssh-keygen` to generate a new key. The snippet below,
creates the key `your_key_name`. Replace this with your own name or
accept the default name, `id_rsa`.

```
[etceuser@host]$ ssh-keygen -b 4096 -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/etceuser/.ssh/id_rsa): /home/etceuser/.ssh/your_key_name
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/etceuser/.ssh/your_key_name.
Your public key has been saved in /home/etceuser/.ssh/your_key_name.pub.
The key fingerprint is:
SHA256:9JFmGq+mv9qzW+g/bYPI/0TdTM2zsm9TQffkPgniN8o etceuser@host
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

[etceuser@host]$ ls -1 /home/etceuser/.ssh/your_key_name*
/home/etceuser/.ssh/your_key_name
/home/etceuser/.ssh/your_key_name.pub
```

### Add The Key To `authorized_keys`

On the SSH server, `sshd` consults a file listing the set of public
keys it accepts when a connection and authentication attempt occurs.
The default file location is .ssh/authorized_keys in the home
directory of the target user account.

The [ETCE Tutorial](https://github.com/adjacentlink/python-etce-tutorial/wiki),
executes on your local machine. The EMANE demonstrations in the
tutorial require privileged access to launch `emane`. In order to work
through the tutorial, add your public key to the `authorized_keys`
file for yourself and for the `root` user:

```
[etceuser@host]$ cat /home/etceuser/.ssh/your_key_name.pub >> /home/etceuser/.ssh/authorized_keys
[etceuser@host]$ sudo su -
[etceuser@host]$ cat /home/etceuser/.ssh/your_key_name.pub >> /root/.ssh/authorized_keys
```

### SSH Config

The `etce-test` application accepts an `sshkey` argument to name the
key to use when running tests. This can become tedious though. ETCE
will also accept a key specified in your SSH configuration file. This
`Host` stanza, added to the end of `~/.ssh/config`, will select
`your_key_name` for public key authentication when connecting to host
not covered by any previous rule:

```
Host *
  HashKnownHosts no
  HostKeyAlgorithms ssh-rsa
  PreferredAuthentications publickey
  IdentityFile /home/etceuser/.ssh/your_key_name
```

The `PreferredAuthentications` and `IdentityFile` parameters configure
your default authentication mechanism to public key using
`your_key_name`.  The other two parameters help to address the
restrictions of the ETCE based Paramiko SSH client. The
`HostKeyAlgorithms` setting indicates to servers that RSA is your
preferred algorithm. `HashKnownHosts no` prevents entries in the local
`known_hosts` file from being
[hashed](https://github.com/paramiko/paramiko/issues/1263).  ETCE
recognized entries will appear this way:

```
HOSTNAME1 ssh-rsa AAAAB3NzaC1yc2EAAA...
HOSTNAME2 ssh-rsa AAAAzia39aoaAAAQD6...
  ...
```
