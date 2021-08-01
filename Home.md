Welcome to the rsbackup wiki!

* [www.greenend.org.uk/rjk/rsbackup/](http://www.greenend.org.uk/rjk/rsbackup/) for links to documentation etc.
* [[Interpretation of Issue Labels]]
* [[Visualization]]

## FAQ

### I want to use a non-default SSH port

Add a section for the host in `.ssh/config`. See the **Port** option in [ssh_config(5)](https://linux.die.net/man/5/ssh_config) for details.

## Platform Support

rsbackup is primarily developed on [Debian Linux](https://www.debian.org).  The following pages discuss building it on other platforms:

* [[macOS Support]]
* [[FreeBSD Support]]
* [[CentOS and Fedora Support]]

I half-heartedly try to keep the build system independent of Bash but sometimes [the poor behaviour of other shells](https://github.com/ewxrjk/rsbackup/commit/a1513add2f0397057cc71de9e7a94b81a7b655d4) means Bash dependencies persist for a while.

## Future Directions

### Concurrency

The only remaining concurrency issue is concurrency within a single host, issue #58. Backing up a given volume twice concurrently to a single device seems like it might actually make some sense, essentially sharing read IO between the two backups. However I have no firm plans about this.

### Deprecation Policy

Where practical I keep compatibility for at least 2 years after a release advertising a future compatibility break.

## PGP

rsbackup tags and releases are signed with 9006 B0ED 710D B81B 76D3  68D9 D338 8BA1 8A74 1BEF.