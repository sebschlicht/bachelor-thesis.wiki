[Circus](http://circus.readthedocs.org/en/0.11.1/) allows to add commands to Circus and the documentation has a section showing [how to define a new command](http://circus.readthedocs.org/en/0.11.1/for-devs/adding-commands/).
However, the example shown did not work out-of-the-box for me.
This tutorial guides you through the process of creating a new command and adding it to your Circus instance.

## Create Circus command
At first create your command. You can use this script as a template.

    from circus.commands.base import Command
    from circus.exc import ArgumentError, MessageError
    
    class Configure(Command):
      """
      Description:
      Command to configure a cluster node.
      At the moment this includes Neo4j and Titan.
      The command contains the IP address of the target node and all
      other nodes that are part of the cluster.
      """

      name = "configure"

      # Set waiting to True or False to define your default behavior
      # - If waiting is True, the command is run synchronously, and the client
      #   may get back results.
      # - If waiting is False, the command is run asynchronously on the server
      #   and the client immediately gets back an 'ok' response
      #
      #   By default, commands are set to waiting = False
      waiting = True

      # options
      options = [
        # no_idea, name, default_value, description
        ('', 'address', None, 'IP address of the cluster node'),
        ('', 'cluster', None, 'IP addresses of all cluster nodes')
      ]

      def message(self, *args, **opts):
        # validate arguments when using `circusctl` via console
        # map console arguments to options
        numArgs = 2
        if len(args) < numArgs:
          raise ArgumentError('Invalid number of arguments.')
        if len(args) == numArgs:
          opts['address'] = args[0]
          opts['cluster'] = args[1].split(',')
        return self.make_message(**opts)

      def validate(self, props):
        # validate arguments, can changes props
        # throws ArgumentError if invalid in total
        # throws MessageError if content invalid
        if not 'address' in props:
          raise MessageError('address is missing')
        if not 'cluster' in props:
          raise MessageError('cluster is missing')          

      def execute(self, arbiter, props):
          # the execute method is the core of the command: put here all the
          # logic of the command and return a dict containing the values you
          # want to return, if any
          return {'ididit': True}

      def console_msg(self, msg):
          # (optional, returns arbiter status by default)
          # msg is what is returned by the execute method.
          # this method is used to format the response for a console (it is
          # used for instance by circusctl to print its messages)
          return msg['ididit']

## Register circus command
The next step is to locate the directory where you have to put your command script.
If you installed Circus permanently as shown in the [installation documentation](http://circus.readthedocs.org/en/0.11.1/installation/) you will find the Circus library in

    /usr/local/lib/python2.7/dist-packages/circus

if installed temporarily into a virtual environment as suggested by the [step-by-step tutorial](http://circus.readthedocs.org/en/0.11.1/tutorial/step-by-step/) it will be located in

    /tmp/circus/lib/python2.7/dist-packages/circus

Circus commands have to be put in the `commands` directory inside this library folder.  
Please note that I use Python 2.7 and your path may slightly differ if you use a different version.  

Next to adding your script to this directory you have to add it to the import statement in the initialization script `__init__.py` in order to register your command to Circus.

That's it! You can now call your command via `circusctl`.  
Example call for the configure command:

    $ bin/circusctl configure 127.0.0.1 127.0.0.1,127.0.0.2

## Use [Circus library](http://circus.readthedocs.org/en/0.11.1/for-devs/library/)
If you want to [use circus as a library](http://circus.readthedocs.org/en/0.11.1/for-devs/#using-circus-as-a-library) in your other projects you may have to make its code available for Python, for instance when installed Circus temporarily, according to the [step-by-step tutorial](http://circus.readthedocs.org/en/0.11.1/tutorial/step-by-step/).
Besides other places [Python searches in the current directory](https://docs.python.org/2/tutorial/modules.html#the-module-search-path) for modules that should be imported.
Simply create a link `circus` to the Circus library in the directory of your script:

    $ ln -s /tmp/circus/lib/python2.7/site-packages/circus circus
    $ python custom_command.py

Again, please note that I use Python 2.7 and your path may slightly differ if you use a different version.  
This method is also necessary if you want to test your command separated from Circus.

## Usage
If you want to use the command remotely via `circusctl` or ZMQ you have to make sure to add the command to **both** the machine executing Circus and the one controlling Circus remotely. Otherwise you will see an error message similar to:

    *** Unknown syntax: configure

## Errors you might encounter when following the current documentation

### Missing import statements
When you create a command according to the documentation you might get errors similar to the following when you start circus

    Traceback (most recent call last):
      File "/tmp/circus/bin/circusd", line 9, in <module>
        load_entry_point('circus==0.11.1', 'console_scripts', 'circusd')()
      ...
      File "/tmp/circus/local/lib/python2.7/site-packages/circus/commands/__init__.py", line 1, in <module>
        from circus.commands import (   # NOQA
      File "/tmp/circus/local/lib/python2.7/site-packages/circus/commands/configure.py", line 15, in <module>
        class Configure(Command):
    NameError: name 'Command' is not defined

or when you try to use your command e.g. via `circusctl`:

    Traceback (most recent call last):
      File "/tmp/circus/local/lib/python2.7/site-packages/circus/circusctl.py", line 115, in run
        return self.dispatch(args)
      File "/tmp/circus/local/lib/python2.7/site-packages/circus/circusctl.py", line 153, in dispatch
        msg = command.message(*args.args, **opts)
      File "/tmp/circus/local/lib/python2.7/site-packages/circus/commands/configure.py", line 54, in message
        raise ArgumentError('Invalid number of arguments.')
    NameError: global name 'ArgumentError' is not defined

or

    ...
    NameError: global name 'MessageError' is not defined

This is because Python does not know these classes per default, they come with circus.
Add the following import statements in order to get rid of these errors:

    from circus.commands.base import Command
    from circus.exc import ArgumentError, MessageError

### Message function missing
If you follow the current circus documentation and try to call your command you might the following error:

    Traceback (most recent call last):
      File "/tmp/circus/local/lib/python2.7/site-packages/circus/circusctl.py", line 115, in run
        return self.dispatch(args)
      File "/tmp/circus/local/lib/python2.7/site-packages/circus/circusctl.py", line 153, in dispatch
        msg = command.message(*args.args, **opts)
      File "/tmp/circus/local/lib/python2.7/site-packages/circus/commands/base.py", line 77, in message
        raise NotImplementedError("message function isn't implemented")
    NotImplementedError: message function isn't implemented

This is because you need to define a message function: When you send commands via ZMQ directly you send JSON and thus already mapped arguments to their name. However, when using `circusctl` via the terminal you have to map the arguments yourself. If you would not do this the default values will take place.

Here is a simple example for the `message` function without any argument value validation:

    def message(self, *args, **opts):
      numArgs = 2
      if len(args) < numArgs:
        raise ArgumentError('Invalid number of arguments.')
      if len(args) == numArgs:
        opts['address'] = args[0]
        opts['cluster'] = args[1].split(',')
      return self.make_message(**opts)

Argument explanation:
1. an IP address
2. a comma-separated (no spaces!) list of IP addresses forming a cluster

## References
* [source code of built-in commands](https://github.com/circus-tent/circus/blob/master/circus/commands)