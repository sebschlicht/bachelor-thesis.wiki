# Why
There is a point where you might not want to start/stop Titan asynchronously anymore, but gain control over the process using a process management tool like [Circus](http://circus.readthedocs.org/en/0.11.1/), e.g. to control it easily using a remote machine or gain process resource information at any time.

# Usage
The synchronous Titan starter is [available for download](../blob/master/src/main/resources/titan-circus.sh) and has to be put in `$TITAN_HOME/bin/`. The starter starts Rexster, Titan and Cassandra. Please note that the default Rexster configuration appendix is `cluster-cassandra`.

You can then call it manually or use it in the Circus configuration `circus.ini`:

    [watcher:titan]
    cmd = /var/lib/titan/bin/titan-circus.sh
    numprocesses = 1

In order to start it, you may have to set appropriate file permissions for `$TITAN_HOME/db`.  

# How
While the default script allows to start/stop Titan it is not able to be used by Circus since it returns immediately. However, you can modify the script to behave as necessary:

The new script will start Titan and block as long as Titan is running.
If the script is stopped, e.g. by Control + C or by receiving SIGTERM, it will stop Titan as well.

## Remove disown
At first we remove the `disown` statement in line 155.
The statement unbinds child processes of the script but we do not want this to happen.

## Remove control call
The next step is to remove the `if` block starting in line 266.
It calls the function matching to the action (start, stop, aso.) passed to the script but we have a fixed control flow and do not want to have such option.

## Wait and Trap
We want the script to block after Titan was started.
It is as simple as waiting for the child process spawned by the Titan `start` function.

In order to stop Titan on exit we add a trap that cleans up.

Insert the code at the end of the script:

    function clean_up {
      # prevent from being executed twice when receing HUP/TERM signal
      trap - EXIT
      stop
      exit $1
    }
    trap clean_up HUP TERM EXIT

    # start Titan and block until stopped
    start
    wait
