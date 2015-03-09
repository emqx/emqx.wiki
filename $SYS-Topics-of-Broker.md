# $SYS Topics of Broker


## Overview

For eMQTT is clustered, $SYS Topics of broker is started with:

```
$SYS/brokers/${node}
```

${node} is erlang node of clustered brokers. For example:

```
$SYS/brokers/emqtt@host1/version
$SYS/brokers/emqtt@host2/version
```

## Broker Topics

Topic                          | Description
-------------------------------|------------
$SYS/brokers                   | Broker nodes
$SYS/brokers/${node}/version   | Broker Version
$SYS/brokers/${node}/uptime    | Broker Uptime
$SYS/brokers/${node}/datetime  | Broker DateTime
$SYS/brokers/${node}/sysdescr  | Broker Description


## Client Topics

Topic                                | Description
-------------------------------------|------------
$SYS/brokers/${node}/clients/count   | count of current connected clients
$SYS/brokers/${node}/clients/max     | max connected clients in the same time

## Subscriber Topics

Topic                                  | Description
---------------------------------------|------------
$SYS/brokers/${node}/subscribers/count | count of current subscribers
$SYS/brokers/${node}/subscribers/max   | max number of subscribers
$SYS/brokers/${node}/topics/count      | count of current topics

## Bytes sent and received

Topic                               | Description
------------------------------------|------------
$SYS/brokers/${node}/bytes/received | MQTT Bytes Received since broker started
$SYS/brokers/${node}/bytes/sent     | MQTT Bytes Sent since the broker started

## Packets sent and received
 
Topic                                         | Description
----------------------------------------------|------------
$SYS/brokers/${node}/packets/received         | MQTT Packets received
$SYS/brokers/${node}/packets/sent             | MQTT Packets sent
$SYS/brokers/${node}/packets/connect          | MQTT CONNECT Packet received
$SYS/brokers/${node}/packets/connack          | MQTT CONNACK Packet sent
$SYS/brokers/${node}/packets/publish/received | MQTT PUBLISH packets received
$SYS/brokers/${node}/packets/publish/sent     | MQTT PUBLISH packets sent
$SYS/brokers/${node}/packets/subscribe        | MQTT SUBSCRIBE Packets received
$SYS/brokers/${node}/packets/suback           | MQTT SUBACK packets sent
$SYS/brokers/${node}/packets/unsubscribe      | MQTT UNSUBSCRIBE Packets received
$SYS/brokers/${node}/packets/unsuback         | MQTT UNSUBACK Packets sent
$SYS/brokers/${node}/packets/pingreq          | MQTT PINGREQ packets received
$SYS/brokers/${node}/packets/pingresp         | MQTT PINGRESP Packets sent
$SYS/brokers/${node}/packets/disconnect       | MQTT DISCONNECT Packets received

## Messages sent and received

Topic                                  | Description
---------------------------------------|-------------------
$SYS/brokers/${node}/messages/received | Messages Received
$SYS/brokers/${node}/messages/sent     | Messages Sent
$SYS/brokers/${node}/messages/retained | Messages Retained
$SYS/brokers/${node}/messages/stored   | TODO: Messages Stored
$SYS/brokers/${node}/messages/dropped  | Messages Dropped

## VM Load Topics

TODO...

## Sys Interval

sys_interval: 1 minute defualt