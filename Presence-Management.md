
# HTTP API

GET http://t.emqtt.io:8083/presences

RETURN 200 OK

```
[{status: connected, ipaddr: "192.168.0.10", session: false, protoco: 3 | 4, connack: 0-5, ts: 19382783},
 {status: disconnected, ipaddr: "192.168.0.20", reason: normal | tcp_closed | duplicated, ts: 19382783}]
```

GET http://t.emqtt.io:8080/presences?clientid = clientid

RETURN 200 OK

```
{status: connected, ipaddr: "192.168.0.10", session: false, protoco: 3 | 4, connack: 0-5, ts: 19382783}
```

# SYS Topics

$SYS/brokers/${node}/presences/clientId

{status: connected, ipaddr: "192.168.0.10", session: false, protoco: 3 | 4, connack: 0-5, ts: 19382783}

{status: disconnected, ipaddr: "192.168.0.20", reason: normal | tcp_closed, ts: 19382783}.

