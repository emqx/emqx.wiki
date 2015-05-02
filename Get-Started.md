## Overview

emqttd is a massively scalable and clusterable MQTT V3.1/V3.1.1 broker written in Erlang/OTP. emqttd support both MQTT V3.1/V3.1.1 protocol specification with extended features.

emqttd aims to provide a solid, enterprise grade, extensible open-source MQTT broker that could support ten millions of concurrent MQTT clients.

TODO: Application Graph...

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

Download binary packages from [http://emqtt.io/downloads](http://emqtt.io/downloads).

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

## Build

emqttd requires Erlang R17+ to build from source. 

Erlang R17+ and git client should be installed before building emqttd.

Then:

```
git clone https://github.com/emqtt/emqttd.git

cd emqttd && make && make dist
```

## Configuration

All configuration files in 'etc/' folder include:

     File   | Description
------------|-------------
etc/vm.args | Erlang Node Arguments
etc/emqttd.config | emqttd Broker Config
etc/plugins.config | emqttd plugins to load
etc/acl.config | ACL Rules Config
etc/clients.config | Authentication with clientId
etc/ssl/*          | SSL certificate and key files

### etc/vm.args

```
##-------------------------------------------------------------------------
## Name of the node
##-------------------------------------------------------------------------
-name emqttd@127.0.0.1

## Cookie for distributed erlang
-setcookie emqttdsecretcookie

##-------------------------------------------------------------------------
## Mnesia dir. NOTICE: quote the dir with '" "'
##-------------------------------------------------------------------------
-mnesia dir '"data/mnesia"'

##-------------------------------------------------------------------------
## Flags
##-------------------------------------------------------------------------

## Heartbeat management; auto-restarts VM if it dies or becomes unresponsive
## (Disabled by default..use with caution!)
##-heart
-smp true

## Enable kernel poll and a few async threads
+K true
+A 32

## max process numbers
+P 1000000

##-------------------------------------------------------------------------
## Env
##-------------------------------------------------------------------------

## Increase number of concurrent ports/sockets
-env ERL_MAX_PORTS 4096

-env ERTS_MAX_PORTS 4096

#-env ERL_MAX_ETS_TABLES 1024

## Tweak GC to run more often
##-env ERL_FULLSWEEP_AFTER 1000

```

### etc/emqttd.config

This is the main erlang application file for emqttd broker. You could configure authentication, ACL, mqtt protocol parameters and listeners of the broker.

#### configure authentication and ACL

```erlang
    %% Authentication and Authorization
    {access, [
        %% Authetication. Anonymous Default
        {auth, [
            %% Authentication with username, password
            %{username, []},
            %% Authentication with clientid
            %{clientid, [{password, no}, {file, "etc/clients.config"}]},
            %% Allow all
            {anonymous, []}
        ]},
        %% ACL config
        {acl, [
            %% Internal ACL module
            {internal,  [{file, "etc/acl.config"}, {nomatch, allow}]}
        ]}
    ]},
```

#### configure MQTT protocol

```erlang
    %% MQTT Protocol Options
    {mqtt, [
        %% Packet
        {packet, [
            %% Max ClientId Length Allowed
            {max_clientid_len, 1024},
            %% Max Packet Size Allowed, 4K default
            {max_packet_size,  4096}
        ]},
        %% Client
        {client, [
            %TODO: Network ingoing limit
            %{ingoing_rate_limit, '64KB/s'}
            %TODO: Reconnet control
        ]},
        %% Session
        {session, [
            %% Expired after 24 hours
            {expires, 24},
            %% Max offline message queue
            {max_queue, 100},
            %% Store Qos0?
            {store_qos0, false}
        ]}
    ]},
```

#### configure broker paramters

```erlang
    %% Broker Options
    {broker, [
        %% System interval of publishing broker $SYS messages
        {sys_interval, 60},

        %% Retained messages
        {retained, [
            %% Max number of retained messages
            {max_message_num, 100000},
            %% Max Payload Size of retained message
            {max_playload_size, 4096}
        ]},
        %% PubSub
        {pubsub, [
            %% default should be scheduler numbers
            %% {pool_size, 4}
        ]},
        %% Bridge
        {bridge, [
            %%TODO: bridge queue size
            {max_queue_len, 1000},
            %% Ping Interval of bridge node
            {ping_down_interval, 1} %seconds
        ]}
    ]},
```

#### configure listeners

```erlang
    %% Listeners
    {listeners, [
        {mqtt, 1883, [
            %% Size of acceptor pool
            {acceptors, 16},
            %% Maximum number of concurrent clients
            {max_clients, 1024},
            %% Socket Access Control
            {access, [{allow, all}]},
            %% Socket Options
            {sockopts, [
                {backlog, 1024}
                %Set buffer if hight thoughtput
                %{recbuf, 4096},
                %{sndbuf, 4096}
                %{buffer, 4096},
            ]}
        ]},
        {mqtts, 8883, [
            %% Size of acceptor pool
            {acceptors, 4},
            %% Maximum number of concurrent clients
            {max_clients, 1024},
            %% Socket Access Control
            {access, [{allow, all}]},
            %% SSL certificate and key files
            {ssl, [{certfile, "etc/ssl.crt"},
                   {keyfile,  "etc/ssl.key"}]},
            %% Socket Options
            {sockopts, [
                {backlog, 1024}
                %{buffer, 4096},
            ]}
        ]},
        %% HTTP and WebSocket Listener
        {http, 8083, [
            %% Size of acceptor pool
            {acceptors, 4},
            %% Maximum number of concurrent clients
            {max_clients, 512},
            %% Socket Access Control
            {access, [
                {allow, "127.0.0.1"},
                {deny, all}
            ]},
            %% Socket Options
            {sockopts, [
                {backlog, 1024}
                %{buffer, 4096},
            ]}
        ]}
    ]}

```

### etc/plugins.config

Plugin is a normal erlang application in 'plugins' folder. Plugin is aimed to extend the broker.

Plugin applications that will be loaded when broker startup are configured in this file.

For example:

```erlang
[
 {emqttd_plugin_demo, [
    {config, value}
 ]}
].
```

### etc/acl.config

Configuration file for [ACL](ACL Design). Allow 'localhost' to pubsub '$SYS/#' and '#' by default.

```
%%%-----------------------------------------------------------------------------
%%
%% [ACL Design](https://github.com/emqtt/emqttd/wiki/ACL-Design)
%%
%% -type who() :: all | binary() |
%%               {ipaddr, esockd_access:cidr()} |
%%               {client, binary()} |
%%               {user, binary()}.
%%
%% -type access() :: subscribe | publish | pubsub.
%%
%% -type topic() :: binary().
%%
%% -type rule() :: {allow, all} |
%%                {allow, who(), access(), list(topic())} |
%%                {deny, all} |
%%                {deny, who(), access(), list(topic())}.
%%
%%%-----------------------------------------------------------------------------

{allow, {ipaddr, "127.0.0.1"}, pubsub, ["$SYS/#", "#"]}.

{deny, all, subscribe, ["$SYS/#", {eq, "#"}]}.

{allow, all}.
```

### etc/clients.config

When authentication with clientIds enabled in 'etc/emqttd.config':

```
        {auth, [
            %% Authentication with clientid
            {clientid, [{password, no}, {file, "etc/clients.config"}]}
        ]},
```

All allowed clientId, ipAddress could be configured in this file, for example:

```
testclientid0
testclientid1 127.0.0.1
testclientid2 192.168.0.1/24
```

### etc/ssl/

SSL certificate and key files used by MQTT(SSL) and WebSocket(SSL).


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

### Query Status

'./bin/emqttd_ctl status' to query running status of broker.

```sh
feng$ ./bin/emqttd_ctl status
Node 'emqttd@127.0.0.1' is started
emqttd is running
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

### Cluster nodes

'./bin/emqttd_ctl cluster <Node>' to cluster with a disc_copy node.

## Cluster  

[Cluster Design Wiki](Cluster Design).

Suppose we cluster two nodes on hosts:

Node | Host   | IpAddress  
-----|--------|-------------
node1(disc_copy)| host1 | 192.168.0.10
node2(ram_copy) | host2  | 192.168.0.20

Steps:

### Configure and start 'node1'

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

### Configure and start 'node2'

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

### Cluster two nodes

Run './bin/emqttd_ctl cluster' on host2:

```sh
./bin/emqttd_ctl cluster emqttd@192.168.0.10
```

And then check clustered nodes on any host:

```sh
./bin/emqttd_ctl cluster
```

## HTTP and WebSocket

### HTTP Publish

emqttd support HTTP API to publish message from your business server to MQTT clients. For example:

```
curl -v --basic -u user:passwd -d "qos=1&retain=0&topic=/a/b/c&message=hello from http..." -k http://localhost:8083/mqtt/publish
```

#### HTTP API URL

```
HTTP POST http://host:8083/mqtt/publish
```

#### HTTP Parameters

Name    |  Description
--------|---------------
qos     |  QoS(0, 1, 2)
retain  |  Retain(0, 1)
topic   |  Topic
message |  Message

### WebSocket(SSL)

emqttd support MQTT Protocol over WebSocket(SSL).

#### WebSocket URI

```
ws(s)://host:8083/mqtt 
```
#### WebSocket 'Sec-WebSocket-Protocol'

'mqttv3.1' or 'mqttv3.1.1' 

## Version

0.7(draft)
