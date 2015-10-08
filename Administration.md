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
borker stats                            #query broker statistics of clients, topics, subscribers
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

## './bin/emqttd_ctl status' to query alive status of the broker

```sh
feng$ ./bin/emqttd_ctl status
Node 'emqttd@127.0.0.1' is started
emqttd is running
```

## './bin/emqttd_ctl broker stats' to query broker stats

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

## './bin/emqttd_ctl broker metrics' to query metrics

Query bytes, packets and messages published/received of broker.

```sh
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

## './bin/emqttd_ctl cluster' to cluster with other node

```
cluster [<Node>]                        #cluster with node, query cluster info
```

## './bin/emqttd_ctl clients' to admin clients

```
clients list                            #list all clients
clients show <ClientId>                 #show a client
clients kick <ClientId>                 #kick a client
```

## './bin/emqttd_ctl sessions' to query sessions

```
sessions list                           #list all sessions
sessions list persistent                #list all persistent sessions
sessions list transient                 #list all transient sessions
sessions show <ClientId>                #show a session
```

## './bin/emqttd_ctl plugins' to manage plugins

```
plugins list                            #query loaded plugins
plugins load <Plugin>                   #load plugin
plugins unload <Plugin>                 #unload plugin
```

## './bin/emqttd_ctl bridges' to manage bridges

```
bridges list                            #query bridges
bridges options                         #bridge options
bridges start <Node> <Topic>            #start bridge
bridges start <Node> <Topic> <Options>  #start bridge with options
bridges stop <Node> <Topic>             #stop bridge
```

## './bin/emqttd_ctl vm' to query Erlang VM

```
vm all                                  #query info of erlang vm
vm load                                 #query load of erlang vm
vm memory                               #query memory of erlang vm
vm process                              #query process of erlang vm
vm io                                   #queue io of erlang vm
```

## './bin/emqttd_ctl mnesia' to query mnesia

```
mnesia                                  #mnesia system info
```

## './bin/emqttd_ctl trace' to trace clients or topics

```
trace list                              #query all traces
trace client <ClientId> <LogFile>       #trace client with ClientId
trace client <ClientId> off             #stop to trace client
trace topic <Topic> <LogFile>           #trace topic with Topic
trace topic <Topic> off                 #stop to trace Topic
```

## './bin/emqttd_ctl listeners' to query TCP listeners

```
listeners                               #query broker listeners
```