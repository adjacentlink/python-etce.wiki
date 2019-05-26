An *ETCE Wrapper* encapsulates the details of configuring, starting
and stopping a single application (the *wrapped* application).  Each
Wrapper is a Python class that inherits from the common `Wrapper` base
class. Wrappers are installed in a known (configurable) location on
ETCE Field Nodes.  The Control Node dynamically loads wrappers to
start and stop applications on Field members. Users extend ETCE by
writing Wrappers for new applications.


```Python
class Wrapper:
    '''
    The common base class for all ETCE Wrappers.
    '''
    def register(self, registrar):
        ''' 
        Optional method for registering:

         1. The name of the input file whose presence triggers the wrapper
            to run the wrapped application.

         2. The name of any output file created by the wrapper. This is a 
            convenience method allowing the context builds an absolute 
            filename to the common directory where test artifacts are stored.

         3. Arguments accepted by the wrapper for customizing execution - 
            typically a subset of the wrapped application's command line
            arguments. The exposed arguments can be set at runtime.
        '''
        pass


    def prerun(self, ctx):
        '''
        Optional method, called just before *run* to test or enforce wrapper 
        preconditions (if any) for running. The wrapper should throw an 
        PreconditionError when a precondition fails. 
        '''
        pass
        
        
    def run(self, ctx):
        '''
        Required method called to start the wrapped application.
        '''
        raise NotImplementedError('Wrapper.run')


    def postrun(self, ctx):
        '''
        Optional method, called just after *run* to test or enforce wrapper
        postconditions (if any) for running. The wrapper should throw an 
        PostconditionError when a postcondition fails. 
        '''
        pass


    def stop(self, ctx):
        '''
        Required method called to stop the wrapped application.
        '''
        raise NotImplementedError('Wrapper.stop')
```

Here is an example for running the Linux `top`:


```Python
class Top(Wrapper):
    '''
    Periodically log information from the Linux "top" command.
    '''
    def register(self, registrar):
        registrar.register_argument('periodsecs',
                                    5,
                                    'the number of seconds to ' \
                                    'sleep/wait between readings.')

        registrar.register_infile_name('top.flag')

        registrar.register_outfile_name('top.log')


    def run(self, ctx):
        if not ctx.args.infile:
            return

        periodsecs = ctx.args.periodsecs
        
        command = 'top -b -d%s' % periodsecs

        ctx.daemonize(command,
                      starttime=ctx.args.starttime,
                      stdout=ctx.args.outfile)


    def stop(self, ctx):
        ctx.stop()
```

Use the `etce-wrapper` application to query details about installed wrappers.

```
[etceuser@host]$ etce-wrapper list
emane.emane
emane.emanecommand
emane.emaneeventservice
emane.emaneeventtdmaschedule
 ...
utils.sleepwait
utils.smcrouted
utils.sysctlutil
utils.top
utils.zebra

[etceuser@host]$ etce-wrapper list -v utils.top
---------
utils.top
---------
description:

    Periodically log information from the Linux "top" command.

input file name:
      top.flag
output file name:
      top.log
arguments:
      periodsecs
                the number of seconds to sleep/wait between readings.
                default: 5
```