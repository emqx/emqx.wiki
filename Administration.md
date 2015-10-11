## Overview

'./bin/emqttd_ctl' could be used to query and administrate emqttd broker.

```sh
$ ./bin/emqttd_ctl
Usage: emqttd_ctl
--------------------------------------------------------------------------------
status                                  #query broker status
--------------------------------------------------------------------------------
broker                                  #query broker version, uptime and description
broker pubsub                           #query process_info of pubsub
broker stats                            #query broker statistics of clients, topics, subscribers
broker metrics                          #query broker metrics
--------------------------------------------------------------------------------
cluster [<Node>]                        #cluster with node, query cluster info
--------------------------------------------------------------------------------
clients list                            #list all clients
clients show <ClientId>                 #show a client
clients kick <ClientId>                 #kick a client
--------------------------------------------------------------------------------
sessions list                           #list all sessions
sessions list persistent                #list all persistent sessions
sessions list transient                 #list all transient sessions
sessions show <ClientId>                #show a session
--------------------------------------------------------------------------------
plugins list                            #query loaded plugins
plugins load <Plugin>                   #load plugin
plugins unload <Plugin>                 #unload plugin
--------------------------------------------------------------------------------
bridges list                            #query bridges
bridges options                         #bridge options
bridges start <Node> <Topic>            #start bridge
bridges start <Node> <Topic> <Options>  #start bridge with options
bridges stop <Node> <Topic>             #stop bridge
--------------------------------------------------------------------------------
vm all                                  #query info of erlang vm
vm load                                 #query load of erlang vm
vm memory                               #query memory of erlang vm
vm process                              #query process of erlang vm
vm io                                   #queue io of erlang vm
--------------------------------------------------------------------------------
mnesia                                  #mnesia system info
--------------------------------------------------------------------------------
trace list                              #query all traces
trace client <ClientId> <LogFile>       #trace client with ClientId
trace client <ClientId> off             #stop to trace client
trace topic <Topic> <LogFile>           #trace topic with Topic
trace topic <Topic> off                 #stop to trace Topic
--------------------------------------------------------------------------------
listeners                               #query broker listeners
```

## Query alive status of the broker

```sh
feng$ ./bin/emqttd_ctl status
Node 'emqttd@127.0.0.1' is started
emqttd is running
```

## Query broker stats

Query clients, sessions, topics and subscribers statistics of broker.

```sh
feng$ ./bin/emqttd_ctl broker stats
clients/count       : 0
clients/max         : 0
queues/count        : 0
queues/max          : 0
sessions/count      : 0
sessions/max        : 0
subscribers/count   : 0
subscribers/max     : 0
topics/count        : 34
topics/max          : 34
```

## Query broker metrics

Query bytes, packets and messages published/received of broker.

```sh
feng$ ./bin/emqttd_ctl broker metrics
bytes/received          : 0
bytes/sent              : 0
messages/dropped        : 478
messages/received       : 0
messages/retained       : 2
messages/sent           : 0
packets/connack         : 0
packets/connect         : 0
packets/disconnect      : 0
packets/pingreq         : 0
packets/pingresp        : 0
packets/publish/received: 0
packets/publish/sent    : 0
packets/received        : 0
packets/sent            : 0
packets/suback          : 0
packets/subscribe       : 0
packets/unsuback        : 0
packets/unsubscribe     : 0
```

## Cluster with another node

```
feng$ ./bin/emqttd_ctl cluster emqttd@host2 
```

## Query or kick clients

```
feng$ ./bin/emqttd_ctl clients

clients list                            #list all clients
clients show <ClientId>                 #show a client
clients kick <ClientId>                 #kick a client
```

## Query sessions

```
feng$ ./bin/emqttd_ctl sessions

sessions list                           #list all sessions
sessions list persistent                #list all persistent sessions
sessions list transient                 #list all transient sessions
sessions show <ClientId>                #show a session
```

## Manage plugins

```
feng$ ./bin/emqttd_ctl plugins

plugins list                            #query loaded plugins
plugins load <Plugin>                   #load plugin
plugins unload <Plugin>                 #unload plugin
```

## Manage bridges

```
feng$ ./bin/emqttd_ctl bridges

bridges list                            #query bridges
bridges options                         #bridge options
bridges start <Node> <Topic>            #start bridge
bridges start <Node> <Topic> <Options>  #start bridge with options
bridges stop <Node> <Topic>             #stop bridge
```

## Query Erlang VM

```
/bin/emqttd_ctl vm help

vm all                                  #query info of erlang vm
vm load                                 #query load of erlang vm
vm memory                               #query memory of erlang vm
vm process                              #query process of erlang vm
vm io                                   #queue io of erlang vm
```

## Mnesia system info

```
feng$ ./bin/emqttd_ctl mnesia

===> System info in version "4.12.5", debug level = none <===
opt_disc. Directory "/Users/feng/Releases/emqttd/rel/emqttd/data/mnesia/emqttd@127.0.0.1" is used.
use fallback at restart = false
running db nodes   = ['emqttd@127.0.0.1']
stopped db nodes   = []
master node tables = []
remote             = []
ram_copies         = [queue,retained,session,subscriber,topic,trie,trie_node]
disc_copies        = [mqtt_admin,schema]
disc_only_copies   = []
[{'emqttd@127.0.0.1',disc_copies}] = [schema,mqtt_admin]
[{'emqttd@127.0.0.1',ram_copies}] = [trie,trie_node,session,retained,queue,
                                     topic,subscriber]
45 transactions committed, 1 aborted, 0 restarted, 17 logged to disc
0 held locks, 0 in queue; 0 local transactions, 0 remote
0 transactions waits for other nodes: []
```

## Trace clients or topics

```
feng$ ./bin/emqttd_ctl trace

trace list                              #query all traces
trace client <ClientId> <LogFile>       #trace client with ClientId
trace client <ClientId> off             #stop to trace client
trace topic <Topic> <LogFile>           #trace topic with Topic
trace topic <Topic> off                 #stop to trace Topic
```

## TCP listeners and statistics

```
feng$ ./bin/emqttd_ctl listeners
listener on http:8083
  acceptors       : 4
  max_clients     : 64
  current_clients : 0
  shutdown_count  : []
listener on mqtts:8883
  acceptors       : 4
  max_clients     : 512
  current_clients : 0
  shutdown_count  : []
listener on mqtt:1883
  acceptors       : 16
  max_clients     : 8192
  current_clients : 0
  shutdown_count  : []
listener on http:18083
  acceptors       : 4
  max_clients     : 512
  current_clients : 0
  shutdown_count  : []
```