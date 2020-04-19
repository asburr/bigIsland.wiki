# Docker footprint

30 to 40 M of memory is reserved when starting a basic Ubuntu container.

# Container processes.

Each container spawns two processes on Unix. These processes are called the containerd-shim and the docker run command that is we used to start the container. The containerd-shim runs as root.

```sh
# Run the container,
$ docker run -ti ubuntu-network bash

# In another window, use the ps command to find that docker creates two
# processes for the above container.
$ ps -ef | grep docker
asburr   18732  5510  0 21:25 pts/2    00:00:00 docker run -ti ubuntu-network bash
root     18771  1549  0 21:25 ?        00:00:00 containerd-shim -namespace moby -workdir /var/lib/containerd/io.containerd.runtime.v1.linux/moby/88ee2c1e2b5a291cc943a005ddf2f29a513ffca0a3d5cebb4887d2b7218ebaab -address /run/containerd/containerd.sock -containerd-binary /usr/bin/containerd -runtime-root /var/run/docker/runtime-runc

# There is the docker daemon itself,
root      2203     1  0 16:18 ?        00:00:06 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```

```sh
# Start a second container,
$ docker run -ti ubuntu-network bash

# Here's threads.
$ ps -ef | grep docker
asburr   19200  8675  0 21:34 pts/3    00:00:00 docker run -ti ubuntu-network bash
root     19236  1549  0 21:34 ?        00:00:00 containerd-shim -namespace moby -workdir /var/lib/containerd/io.containerd.runtime.v1.linux/moby/01f099f45def1b97630ff4699eed7868256c94980f059ca6f5723dec67814838 -address /run/containerd/containerd.sock -containerd-binary /usr/bin/containerd -runtime-root /var/run/docker/runtime-runc
```

# Footprints

```sh
# Before starting the containers,
$ free
              total        used        free      shared  buff/cache   available
Mem:        7721960     2049172     3587424      477152     2085364     4926792
Swap:      15871996           0    15871996
# After one container, +32644kb (32mb)
$ free
              total        used        free      shared  buff/cache   available
Mem:        7721960     2081816     3480972      478752     2159172     4892108
Swap:      15871996           0    15871996
# After second container, +39380kb (39mb)
$ free
              total        used        free      shared  buff/cache   available
Mem:        7721960     2121196     3432808      486632     2167956     4844592
Swap:      15871996           0    15871996
# After shutdown of second container, −31000kb (31mb)
$ free
              total        used        free      shared  buff/cache   available
Mem:        7721960     2090196     3462372      488144     2169392     4874220
Swap:      15871996           0    15871996
# After shutdown of all containers, −30248kb (30mb)
$ free
              total        used        free      shared  buff/cache   available
Mem:        7721960     2059948     3490548      490344     2171464     4902372
Swap:      15871996           0    15871996
```