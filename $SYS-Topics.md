# $SYS Topics of broker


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
$SYS/broker/version   | Broker Version
$SYS/broker/uptime    | Broker Uptime
$SYS/broker/timestamp | Current Time on the broker


## Client Topics

Topic                           | Description
--------------------------------|------------
$SYS/broker/clients/connected   | Client Connected
$SYS/broker/clients/disconnected| Client Disconnected
$SYS/broker/clients/total | total count of connected clients
$SYS/broker/clients/maximum | max active clients connected in the same time

## Subscriber Topic

Topic                           | Description
--------------------------------|------------
$SYS/broker/subscribers/total   | Total Subscribers


## Metrics Topics

### Bytes sent and received

Topic                      | Description
---------------------------|------------
$SYS/broker/bytes/received | Bytes Received since broker started
$SYS/broker/bytes/sent     | Bytes Sent since the broker started

### Packets sent and received

Topic                        | Description
-----------------------------|------------
$SYS/broker/packets/received | Packets received
$SYS/broker/packets/sent     | Packets sent

### Messages sent and received

Topic                        | Description
-----------------------------|-------------------
$SYS/broker/messages/received| Messages Received
$SYS/broker/messages/sent    | Messages Sent
$SYS/broker/messages/retained| Messages Retained
$SYS/broker/messages/stored  | Messages Stored
$SYS/broker/messages/dropped | Messages Dropped

## Load Topics

TODO 
$SYS/broker/load


## Sys Interval

sys_interval: 1 minute defualt