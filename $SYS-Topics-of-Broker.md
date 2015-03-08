# $SYS Topics of Broker


## Overview

For eMQTT is clusterable, $SYS Topics of broker is started with:

```
$SYS/brokers/${node}
```

${node} is one erlang node of clustered brokers. For example:

```
$SYS/brokers/emqtt@host1/version
$SYS/brokers/emqtt@host2/version
```

## Broker Topics

Topic                 | Description
----------------------|------------
$SYS/brokers          | Broker nodes
$SYS/brokers/${node}/version   | Broker Version
$SYS/brokers/${node}/uptime    | Broker Uptime
$SYS/brokers/${node}/timestamp | Current Time on the broker
$SYS/brokers/${node}/description    | Broker Description


## Client Topics

Topic                           | Description
--------------------------------|------------
$SYS/brokers/${node}/clients/connected   | Client Connected
$SYS/brokers/${node}/clients/disconnected| Client Disconnected
$SYS/brokers/${node}/clients/total | total count of connected clients
$SYS/brokers/${node}/clients/maximum | max active clients connected in the same time

## Subscriber Topics of Broker

Topic                           | Description
--------------------------------|------------
$SYS/brokers/${node}/subscribers/total   | Total Subscribers


## Bytes sent and received of Broker

Topic                      | Description
---------------------------|------------
$SYS/brokers/${node}/bytes/received | Bytes Received since broker started
$SYS/brokers/${node}/bytes/sent     | Bytes Sent since the broker started

## Packets sent and received of Broker
 
Topic                        | Description
-----------------------------|------------
$SYS/brokers/${node}/packets/received | Packets received
$SYS/brokers/${node}/packets/sent     | Packets sent
$SYS/brokers/${node}/packets/connect  | CONNECT Packet received
$SYS/brokers/${node}/packets/connack  | CONNACK Packet sent
$SYS/brokers/${node}/packets/publish/received | PUBLISH packets received
$SYS/brokers/${node}/packets/publish/sent | PUBLISH packets sent

$SYS/brokers/${node}/packets/PUBACK,       4).   %% Publish acknowledgment
$SYS/brokers/${node}/packets/PUBREC,       5).   %% Publish received (assured delivery part 1)
$SYS/brokers/${node}/packets/PUBREL,       6).   %% Publish release (assured delivery part 2)
$SYS/brokers/${node}/packets/PUBCOMP,      7).   %% Publish complete (assured delivery part 3)

$SYS/brokers/${node}/packets/subscribe | SUBSCRIBE Packets received
$SYS/brokers/${node}/packets/suback    | SUBACK packets sent
$SYS/brokers/${node}/packets/unsubscribe | UNSUBSCRIBE Packets received
$SYS/brokers/${node}/packets/unsuback   | UNSUBACK Packets sent
$SYS/brokers/${node}/packets/pingreq    | PINGREQ packets received
$SYS/brokers/${node}/packets/pingresp   | PINGRESP Packets sent
$SYS/brokers/${node}/packets/disconnect | DISCONNECT Packets received

## Messages sent and received of broker

Topic                        | Description
-----------------------------|-------------------
$SYS/brokers/${node}/messages/received| Messages Received
$SYS/brokers/${node}/messages/sent    | Messages Sent
$SYS/brokers/${node}/messages/retained| Messages Retained
$SYS/brokers/${node}/messages/stored  | Messages Stored
$SYS/brokers/${node}/messages/dropped | Messages Dropped

## Load Topics

TODO 
$SYS/brokers/${node}/load


## Sys Interval

sys_interval: 1 minute defualt