# Docker performance

## Memory usage per container.

```sh
$ free -b | head -2 | tail -1 | awk '{print $3;}'
1893642240

# Open #1 terminal, start a container.
$ docker run -ti ubuntu-network bash

$ free -b | head -2 | tail -1 | awk '{print $3;}'
1926770688

# Open #2 terminal, start a container.
$ docker run -ti ubuntu-network bash

$ free -b | head -2 | tail -1 | awk '{print $3;}'
1955282944

# Open #3 terminal, start a container.
$ docker run -ti ubuntu-network bash

$ free -b | head -2 | tail -1 | awk '{print $3;}'
1989922816
```
#1: 
#2: 28512256
#3: 34639872
