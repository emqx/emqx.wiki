## Overview

'./bin/emqttd_ctl' command could be used to query and administrate emqttd broker.

```sh
iMac:emqttd feng$ ./bin/emqttd_ctl
Usage: emqttd_ctl
  status                        #query broker status
  vm [ load | memory | process | io ]    #query load, memory, process and io of erlang vm
  broker                        #query broker version, uptime and description
  stats                         #query broker statistics of clients, topics, subscribers
  metrics                       #query broker metrics
  cluster [<Node>]              #query or cluster nodes
  ----------------------------------------------------------------
  plugins list                  #query loaded plugins
  plugins load <Plugin>         #load plugin
  plugins unload <Plugin>       #unload plugin
  ----------------------------------------------------------------
  bridges list                  #query bridges
  bridges start <Node> <Topic>  #start bridge
  bridges stop <Node> <Topic>   #stop bridge
  ----------------------------------------------------------------
  useradd <Username> <Password> #add user
  userdel <Username>            #delete user
  ----------------------------------------------------------------
  listeners                     #query broker listeners
  ----------------------------------------------------------------
  trace list                    #query all traces
  trace client <ClientId> <LogFile>   #trace client with ClientId
  trace client <ClientId> off         #stop to trace client
  trace topic <Topic> <LogFile>       #trace topic with Topic
  trace topic <Topic> off             #stop to trace Topic
```

## Query Status

'./bin/emqttd_ctl status' to query running status of broker.

```sh
feng$ ./bin/emqttd_ctl status
Node 'emqttd@127.0.0.1' is started
emqttd is running
```

## Query Stats

'./bin/emqttd_ctl stats' to query clients, sessions, topics and subscribers statistics of broker.

```sh
feng$ ./bin/emqttd_ctl stats
subscribers/max: 0
topics/count: 31
clients/count: 0
sessions/count: 0
sessions/max: 0
clients/max: 0
subscribers/count: 0
```

## Query Metrics

'./bin/emqttd_ctl metrics' to query bytes, packets and messages metrics of broker.

```sh
bytes/received: 0
bytes/sent: 0
messages/dropped: 124
messages/received: 0
messages/retained/count: 2
messages/sent: 0
messages/stored/count: 0
packets/connack: 0
packets/connect: 0
packets/disconnect: 0
packets/pingreq: 0
packets/pingresp: 0
packets/publish/received: 0
packets/publish/sent: 0
packets/received: 0
packets/sent: 0
packets/suback: 0
packets/subscribe: 0
packets/unsuback: 0
packets/unsubscribe: 0
```
