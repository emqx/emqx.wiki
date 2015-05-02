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

