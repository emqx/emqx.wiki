## Overview

emqttd is a massively scalable and clusterable MQTT V3.1/V3.1.1 broker written in Erlang/OTP. emqttd support both MQTT V3.1/V3.1.1 protocol specification with extended features.

emqttd aims to provide a solid, enterprise grade, extensible open-source MQTT broker that could support ten millions of concurrent MQTT clients.

## Requires

emqttd is cross-platform, could run on windows, linux, freebsd and mac os x.

emqttd requires Erlang R17+ to build from source.

## Features

* Full MQTT V3.1/V3.1.1 protocol specification support
* QoS0, QoS1, QoS2 Publish and Subscribe
* Session Management and Offline Messages
* Retained Messages Support
* Last Will Message Support
* TCP/SSL Connection Support
* MQTT Over Websocket(SSL) Support
* HTTP Publish API Support
* [$SYS/borkers/#](https://github.com/emqtt/emqtt/wiki/$SYS-Topics-of-Broker) Support
* Client Authentication with clientId, ipaddress
* Client Authentication with  username, password.
* Client ACL control with ipaddress, clientid, username.
* Cluster brokers on several servers.
* Bridge brokers locally or remotelly
* 500K+ concurrent clients connections per server
* Extensible architecture with plugin support
* Passed eclipse paho interoperability tests

## Installation

emqttd is very easy to install and takes on about 5 minutes to download and startup.

### Download

Download binary packages from [http://emqtt.io/downloads](http://emqtt.io/downloads].

And then:

```
tar xvf emqttd-platform-0.x.y-beta.tgz && cd emqttd
```

### Startup

Start with console for debug:

```sh
# start console
./bin/emqttd console
```

You could see all RECV/SENT MQTT Packages printed on console.

Start as daemon:

```sh
# start daemon
./bin/emqttd start
```

emqttd will occupy 1883 port for MQTT, 8883 port for MQTT(SSL), 8083 for WebSocket/HTTP.

### Status

```sh
# check status
./bin/emqttd_ctl status
```

### Stop

```sh
# stop
./bin/emqttd stop
```

## Administration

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

### Query Stats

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

### Query Metrics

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


