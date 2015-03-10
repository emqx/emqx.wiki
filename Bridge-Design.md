## Overview

One or more eMQTT brokers could be bridged together. Bridge forward PUBLISH message from one broker node to another. 

Clustered nodes will share/copy the same topics tree, but bridge nodes will not.

## Achitecture

Pub -----> Broker1 ---Foward--> Broker2 --Forward-->Broker3 -> Sub

## API

```erlang
emqttd_bridge_sup:start_bridge(Node, PubSubTopic)
emqttd_bridge_sup:start_bridge(Node, LocalSubTopic, RemotePubTopic)
emqttd_bridge_sup:start_bridge(Node, LocalSubTopic, RemotePubTopic, QoS)
```

## Options

1. cache messages when bridged node down?
2. shutdown bridge when remote down?
3. auto reconnect with remote node?
4. RemoteTopicPrefix??? 

will not support in 0.4.1...

## TODO: Round Robbin Bridge??

--->Bridge Group --> Bridge ->
                 --> Bridge ->
                 --> Bridge ->
                 --> Bridge ->
                 .......