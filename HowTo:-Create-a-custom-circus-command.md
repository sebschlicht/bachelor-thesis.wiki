Circus allows to define [new commands](http://circus.readthedocs.org/en/0.11.1/for-devs/adding-commands/).
Since I found the documentation lacking in information I want to share my knowledge for Python beginners like me.

At first have a look at the circus documentation on [how to define a new command](http://circus.readthedocs.org/en/0.11.1/for-devs/adding-commands/).

In `validate(self, props)` two errors can be raised. 
These are circus related exception classes and according to their [source code](https://github.com/circus-tent/circus/blob/master/circus/commands) their full path names are
* ArgumentError: circus.exc.ArgumentError
* MessageError: circus.exc.MessageError

Simply add

    from circus.exc import ArgumentError, MessageError

to make them available in your custom command file.

Unfortunately this does not work out-of-the-box if you want to test your command separated from circus if you installed circus via pip in a virtual environment, as suggested in the circus documentation.

    $ cd /tmp
    $ virtualenv circus && cd circus
    $ bin/pip install circus

Besides other places [Python searches in the current directory](https://docs.python.org/2/tutorial/modules.html#the-module-search-path) for modules that should be imported.
Simply link to the circus library in the directory used for the virtual environment.

    # make the circus library accessible and run the script tesing my command
    $ ln -s /tmp/circus/lib/python2.7/site-packages/circus circus
    $ python custom_command.py

Note that I am using Python 2.7 and your library path may vary slightly if your version differs.
This method is also necessary if you want to use circus as a library in your scripts.