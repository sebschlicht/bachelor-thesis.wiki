# Why
There is a point where you might not want to start/stop Neo4j as a service anymore, but gain control over the process using a process management tool like [Circus](http://circus.readthedocs.org/en/0.11.1/), e.g. to control it easily using a remote machine or gain process resource information at any time.

# Usage
The synchronous Neo4j starter is [available for download](../blob/master/src/main/resources/neo4j-circus) and has to be put in `$NEO4J_HOME/bin/`.

You can then call it manually or use it in the Circus configuration `circus.ini`:

    [watcher:neo4j]
    cmd = /var/lib/neo4j/bin/neo4j-circus
    numprocesses = 1

In order to start it, you may have to set appropriate file permissions.  
Please note that `service` is not able to watch the status of Neo4j if you use this synchronous starter.
I was not able to figure out why this is not possible, but I am sure that it can be made compatible.

# How
While the Neo4j service allows to start/stop Neo4j it is not able to be used by Circus since it returns immediately. However, you can modify the service script `$NEO4J_HOME/bin/neo4j` to behave as necessary:

The new script will start Neo4j and block as long as Neo4j is running.
If the script is stopped, e.g. by Control + C or by receiving SIGTERM, it will stop Neo4j.

## Remove control switch
At first we remove the control switch starting in line 344.
The switch starts/stop/checks the status of Neo4j regarding to the action passed.
Since we have a fixed control flow we won't have such action arguments.

## Prevent from exiting
Every

    exit 0

has to be replaced by

    return 0

in order to prevent the script from exiting too early.

## Wait and Trap
We want the script to block after Neo4j was started.
It is as simple as waiting for the child process spawned by the Neo4j `startit` function.

In order to stop Neo4j on exit we add a trap that cleans up.

Insert the code at the end of the script:

    function clean_up {
      # prevent from being executed twice when receing HUP/TERM signal
      trap - EXIT
      stopit
      exit $1
    }
    trap clean_up HUP TERM EXIT
    
    # start Neo4j and block until stopped
    WAIT=true
    startit
    wait
