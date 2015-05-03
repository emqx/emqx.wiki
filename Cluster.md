## Overview

Suppose we cluster two nodes on hosts below:

Node | Host   | IpAddress  
-----|--------|-------------
node1(disc_copy)| host1 | 192.168.0.10
node2(ram_copy) | host2  | 192.168.0.20

## Configure and start 'node1'

configure 'etc/vm.args':

```
-name emqttd@192.168.0.10
```

or
```
-name emqttd@host1
```

if host1, host2 added to /etc/hosts of OS.

then start node1:

```sh
./bin/emqttd start
```

## Configure and start 'node2'

configure 'etc/vm.args':

```
-name emqttd@192.168.0.20
```

or
```
-name emqttd@host2
```

then start node2:

```sh
./bin/emqttd start
```

## Cluster two nodes

Run './bin/emqttd_ctl cluster' on host2:

```sh
./bin/emqttd_ctl cluster emqttd@192.168.0.10
```

## Check cluster status

And then check clustered status on any host:

```sh
./bin/emqttd_ctl cluster
```
