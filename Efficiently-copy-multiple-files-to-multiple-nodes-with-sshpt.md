# Problem description
When you want to control a cluster of multiple nodes and copy files in parallel to all of them you might stumble across [sshpt](https://code.google.com/p/sshpt/). `sshpt` does not use SCP via parallel SSH but SFTP to copy a file to multiple machines, similar to `pssh`. As described in the help text it allows to copy a file to a path.

    $ ./sshpt.py --help
    Usage: sshpt.py [options] [command] [arguments...]
    
    Options:    
    -c <file>, --copy-file=<file>
      Location of the file to copy to and optionally execute (-x) on hosts.
    -D <path>, --dest=<path>
      Path where the file should be copied on the remote host (default: /tmp/).

This method has two limitations:

1. You can only copy one file at once. Each file will trigger a new parallel transmission.
2. You can not change the file name: `-D` only accepts directories as argument.

# Solution
We ZIP the files, send the archive to the machines and send a parallel SSH command to unzip and move them to their destination.

## Example usage

    files = [
      ('/home/localuser/test.txt', '/home/remoteuser/test.txt'),
      ('/home/localuser/foo.md', '/home/remoteuser/bar.md')
    ]
    client = SshClient()
    client.doScpMulti(files)

## Background
If we create an archive with all the files we want to copy,

    def doScpMulti(self, files):
      zipArgs = [
        'zip',
        '/tmp/circusman-scp.zip'
      ]
      for f in files:
        zipArgs.append(f[0])
      if not subprocess.check_output(zipArgs):
        return False

only one transmission would be necessary.

      self.doScp('/tmp/circusman-scp.zip', '/tmp/')

When extracting the archive on the remote machine,

      unzipArgs = [
        'unzip -j /tmp/circusman-scp.zip -d /tmp/circusman-scp',
        'rm /tmp/circusman-scp.zip'
      ]

we can move the files to their destinations.

      for f in files:
        parent, filename = ntpath.split(f[0])
        unzipArgs.append('cp /tmp/circusman-scp/' + filename + ' ' + f[1])
      unzipArgs.append('rm -rf /tmp/circusman-scp')
      if not self.doSsh(unzipArgs):
        return False
      return True

`doScp` and `doSsh` both use sshpt to copy a single file to/execute a command on all nodes in parallel.