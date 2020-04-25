# kubernetes

# Pods

A pod is one or more containers and their shared volumes.

Pods are temporal, created and destroyed routinely.

As a pod is created it is assigned a new IP address (localhost-based), UID, and port.

A pod is self contained, with communication between containers in the same pod. 

# Services

One or more pods is a Service.


# installing

## Ansible

```sh
$ sudo apt-add-repository ppa:ansible/ansible
$ sudo apt-get update
$ sudo apt-get install ansible
# Check each host is accessible from ansible server, without password.
$ ssh root@192.0.2.1
$ ssh root@192.0.2.2
$ ssh root@192.0.2.3
$ sudo vi /etc/ansible/hosts
host1 ansible_ssh_host=192.0.2.1
host2 ansible_ssh_host=192.0.2.2
host3 ansible_ssh_host=192.0.2.3
[servers]
$ sudo mkdir /etc/ansible/group_vars
$ sudo vi /etc/ansible/group_vars/servers
---
ansible_ssh_user: root
# test it
$ ansible -m ping all
host1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

host3 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

host2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```
