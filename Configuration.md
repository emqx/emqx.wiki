## Overview

All configuration files in 'etc/' folder include:

     File   | Description
------------|-------------
etc/vm.args | Erlang Node Arguments
etc/emqttd.config | emqttd Broker Config
etc/plugins.config | emqttd plugins to load
etc/acl.config | ACL Rules Config
etc/clients.config | Authentication with clientId
etc/ssl/*          | SSL certificate and key files

## etc/vm.args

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

## etc/emqttd.config

This is the main erlang application file for emqttd broker. You could configure authentication, ACL, mqtt protocol parameters and listeners of the broker.

### Configure authentication and ACL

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

### Configure MQTT Session/Queue

```erlang
    %% MQTT Protocol Options
    {mqtt, [
        %% Packet
        {packet, [
            %% Max ClientId Length Allowed
            {max_clientid_len, 1024},
            %% Max Packet Size Allowed, 64K default
            {max_packet_size,  65536}
        ]},
        %% Client
        {client, [
            %TODO: Network ingoing limit
            %{ingoing_rate_limit, '64KB/s'}
            %TODO: Reconnet control
        ]},
        %% Session
        {session, [
            %% Expired after 2 days
            {expired_after, 48},

            %% Max number of QoS 1 and 2 messages that can be “in flight” at one time.
            %% 0 means no limit
            {max_inflight, 100},

            %% Max retries for unack Qos1/2 messages
            {unack_retries, 3},

            %% Retry after 4, 8, 16 seconds
            {unack_timeout, 4},

            %% Awaiting PUBREL Timeout
            {await_rel_timeout, 8},

            %% Max Packets that Awaiting PUBREL, 0 means no limit
            {max_awaiting_rel, 0}

        ]},
        %% Session
        {queue, [
            %% Max queue length. enqueued messages when persistent client disconnected,
            %% or inflight window is full.
            {max_length, 1000},

            %% Low-water mark of queued messsages
            {low_watermark, 0.2},

            %% High-water mark of queued messsages
            {high_watermark, 0.6},

            %% Queue Qos0 messages?
            {queue_qos0, true}
        ]}
    ]},
```

### Configure broker parameters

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
### Configure extended modules

```
    %% Modules
    {modules, [
        %% Client presence management module.
        %% Publish messages when client connected or disconnected
        {presence, [{qos, 0}]},

        %% Subscribe topics automatically when client connected
        {autosub, [{"$Q/client/$c", 0}]}

        %% Rewrite rules
        %% {rewrite, [{file, "etc/rewrite.config"}]}

    ]},
```

### Configure Listeners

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

## etc/plugins.config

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

## etc/acl.config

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

## etc/clients.config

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

##etc/ssl/

SSL certificate and key files used by MQTT(SSL) and WebSocket(SSL).