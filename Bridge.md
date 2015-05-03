## Overview

One or more emqttd brokers could be bridged together. Bridge forward PUBLISH message from one broker node to another. 

Clustered nodes will share/copy the same topics tree, but bridge nodes will not.

## Achitecture

Pub -----> Broker1 ---Foward--> Broker2 --Forward-->Broker3 -> Sub

## API

```erlang
emqttd_bridge_sup:start_bridge(Node, SubTopic)

emqttd_bridge_sup:start_bridge(Node, SubTopic, Options)
```

## Options

```
-type option()  :: {max_queue_len, pos_integer()} |
                   {qos, mqtt_qos()} |
                   {topic_suffix, binary()} |
                   {topic_prefix, binary()} |
                   {ping_down_interval, pos_integer()}.
```

Option        |     Type        |  Description
--------------|-----------------|---------------
max_queue_len | pos_integer()   | max cache queue length(TODO: still not work)
qos           | mqtt_qos()      | reset qos
topic_suffix  | binary()        | topic suffix when forwarding message
topic_prefix  | binary()        | topic prefix when forwarding message 
ping_down_interval | pos_integer() | ping interval when bridge node down

1. cache messages when bridged node down?
2. shutdown bridge when remote down?
3. auto reconnect with remote node?
4. RemoteTopicPrefix??? 

## Admin Commands

```sh
#query bridges
./bin/emqttd_ctl bridges

#start bridge                       
./bin/emqttd_ctl start_bridge <Node> <Topic>

#stop bridge    
./bin/emqttd_ctl stop_bridge <Node> <Topic>
```
## TODO: Round Robbin Bridge??

--->Bridge Group --> Bridge ->
                 --> Bridge ->
                 --> Bridge ->
                 --> Bridge ->
                 .......
