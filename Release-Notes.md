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
