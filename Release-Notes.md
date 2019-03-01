### 1.1.3

* Add etce-populate-knownhosts script to assist adding field node keys to ssh known_hosts in a format paramiko clients can parse.


### 1.1.2

* Add ParameterConverter class to detect, warn and automatically convert LXC parameters from their LXC version 2 to version 3 names.

* Add an optional attribute "type" to test file overlay and overlaylist argument. type accepts enumerated values string,bool,int or float to explicitly declare the overlay value's type. This fixes cases where the automatic type conversion doesn't work as desired. As an example, a numeric value with leading zeros: 00034, will be converted to an integer 34 internally. For string fields where the leading zeros are required, setting attribute type=string solves the issue.


### 1.1.1

* Change the WrapperContext run and daemonize methods to find, print and run the absolute name of the application name requested by the wrapper. The context searches the environment PATH directories and then a list of optional `extra_paths` provided by the wrapper to find the requested command.

* Add an etce.conf `IGNORE_RUN_WITH_SUDO` configuration parameter to ignore wrapper requests to execute commands with sudo. The default setting "`yes`" sets ETCE to ignore wrapper sudo requests but allows experimentation with creating a non-root user that can execute privileged applications.

* Remove the initscript element filename attribute in the lxcplanfile.xsd schema. `etce-lxc` expects a fixed filename and ignored the user specified value.

* Improve the configure.ac `DISTRIB_` environment variable tests to determine distribution dependent package names, especially for Ubuntu 16 and 18.

* Fix a bug that prevented some field member exceptions from being reported to the user when running a test.


### 1.0.3

* Add policy argument to SSHClient to set the policy to follow when a destination host is not present in the local known_hosts file:

  `reject`:   reject the host and quit

  `warning`:  warn that the host is not trusted but proceed

  `autoadd`:  automatically add the host to known_hosts.

  The default policy is reject.

  Add policy command line arguments to scripts that act as an SSH client.

* Add arguments to etce-kill:

  `nosudo`: do not preface the kill command with sudo on the remote hosts

  `signal`: specify the numeric signal to use to kill

* Change etce-field-exec to create the WORKING_DIRECTORY when it is not present.

* Fix a bug in the platform kill command that allowed a host to errantly read PID files of another host when its hostname is a prefix of the other hostname.

* Add a run_with_sudo method to ArgRegistar to facilitate wrappers that need elevated privileges to run their applications. Print wrapper sudo request in etce-wrapper printouts. Remove the decorator attribute from the steps file schema.

* Add a sudo option to platform kill method so attempts to kill running applications may be done with elevated privileges.

* Improve error messages for errors that occur with ill-formatted mako templates.

* Improve error messages for various errors that may occur starting and stopping lxc containers.

* Add missing files to make dist target.
