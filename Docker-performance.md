# Docker performance

## Memory usage per container.

Each container spawns two processes on Unix. An example is below.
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

The two containerd-shim are mapping some of the same memory. Here's the two pmap, the start of the map are the addresses, the addresses are different starting at the sized map of 35908. Totaling this memory is 36052 kb, or 36 mb 
```sh
19236:   containerd-shim -namespace moby -wor|  18771:   containerd-shim -namespace moby -wo
  Address           Kbytes     RSS   Dirty Mode|  Address           Kbytes     RSS   Dirty Mod
  0000000000400000    2676    2516       0 r-x-|  0000000000400000    2676    2516       0 r-x
  0000000000400000       0       0       0 r-x-|  0000000000400000       0       0       0 r-x
  000000000069d000    3192    2764       0 r---|  000000000069d000    3192    2704       0 r--
  000000000069d000       0       0       0 r---|  000000000069d000       0       0       0 r--
  00000000009bb000     112     108      28 rw--|  00000000009bb000     112     108      28 rw-
  00000000009bb000       0       0       0 rw--|  00000000009bb000       0       0       0 rw-
  00000000009d7000     124      48      48 rw--|  00000000009d7000     124      44      44 rw-
  00000000009d7000       0       0       0 rw--|  00000000009d7000       0       0       0 rw-
  000000c000000000    2048     880     700 rw--|  000000c000000000    2048     840     652 rw-
  000000c000000000       0       0       0 rw--|  000000c000000000       0       0       0 rw-
  000000c000200000   63488       0       0 rw--|  000000c000200000   63488       0       0 rw-
  000000c000200000       0       0       0 rw--|  000000c000200000       0       0       0 rw-
  00007f6123e62000   35908     392     392 rw--|  00007fd351a2e000   35908     388     388 rw-
  00007f6123e62000       0       0       0 rw--|  00007fd351a2e000       0       0       0 rw-
  00007ffd257de000     132      16      16 rw--|  00007fffbbacc000     132      12      12 rw-
  00007ffd257de000       0       0       0 rw--|  00007fffbbacc000       0       0       0 rw-
  00007ffd2591a000      12       0       0 r---|  00007fffbbb04000      12       0       0 r--
  00007ffd2591a000       0       0       0 r---|  00007fffbbb04000       0       0       0 r--
  00007ffd2591d000       8       4       0 r-x-|  00007fffbbb07000       8       4       0 r-x
  00007ffd2591d000       0       0       0 r-x-|  00007fffbbb07000       0       0       0 r-x
  ffffffffff600000       4       0       0 r-x-|  ffffffffff600000       4       0       0 r-x
  ffffffffff600000       0       0       0 r-x-|  ffffffffff600000       0       0       0 r-x
  ---------------- ------- ------- -------     |  ---------------- ------- ------- -------
  total kB          107704    6728    1184     |  total kB          107704    6616    1124 
```

The two containers have no common addresses and the memory in each of these containers is 1006988kb and 933256kb, 1006mb and 933mb, about one GB each.
```sh
19200:   docker run -ti ubuntu-network bash  |  18732:   docker run -ti ubuntu-network bash 
  Address           Kbytes     RSS   Dirty Mode|  Address           Kbytes     RSS   Dirty Mod
....delete the addresses, there were a lot and they are all different addresses with nothing common.
total kB         1006988   63960   27556     |  total kB          933256   63788   27452
```
