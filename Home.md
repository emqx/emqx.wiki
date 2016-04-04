# **Welcome to the Erlang MQTT Broker's wiki!**

emqttd(Erlang MQTT Broker) is a massively scalable and clusterable MQTT V3.1/V3.1.1 broker written in Erlang/OTP.

emqttd is fully open source and licensed under the Apache Version 2.0. emqttd implements both MQTT V3.1 and V3.1.1 protocol specifications, and supports WebSocket, STOMP, SockJS, CoAP and MQTT-SN at the same time.

--
![emqttd](http://docs.emqtt.com/en/latest/_images/emqtt.png)
--

The emqttd project provides a scalable, enterprise grade, extensible open-source MQTT broker for IoT, M2M, Smart Hardware, Mobile Messaging and HTML5 Web Messaging Applications.

Sensors, Mobiles, Web Browsers and Application Servers could be connected by emqttd brokers with asynchronous PUBSUB MQTT messages.

## Erlang MQTT Broker's Documentation

* **[Get started](http://docs.emqtt.com/en/latest/getstarted.html)**
  * [Overview](http://docs.emqtt.com/en/latest/getstarted.html#overview)
  * [Features](http://docs.emqtt.com/en/latest/getstarted.html#features)
  * [Quick Start](http://docs.emqtt.com/en/latest/getstarted.html#quick-start)
  * [Web Dashboard](http://docs.emqtt.com/en/latest/getstarted.html#web-dashboard)
  * [Modules and Plugins](http://docs.emqtt.com/en/latest/getstarted.html#modules-and-plugins)
  * [One Million Connections](http://docs.emqtt.com/en/latest/getstarted.html#one-million-connections)
  * [MQTT Client Libraries](http://docs.emqtt.com/en/latest/getstarted.html#mqtt-client-libraries)

* **[Installation](http://docs.emqtt.com/en/latest/install.html)**
  * [Download Packages](http://docs.emqtt.com/en/latest/install.html#download-packages)
  * [Installing on Linux](http://docs.emqtt.com/en/latest/install.html#installing-on -linux)
  * [Installing on FreeBSD](http://docs.emqtt.com/en/latest/install.html#installing-on-freebsd)
  * [Installing on Mac OS X](http://docs.emqtt.com/en/latest/install.html#installing-on-mac-os-x)
  * [Installing on Windows](http://docs.emqtt.com/en/latest/install.html#installing-on-windows)
  * [Installing From Source](http://docs.emqtt.com/en/latest/install.html#installing-from-source)
  * [TCP Ports Used](http://docs.emqtt.com/en/latest/install.html#tcp-ports-used)
  * [Quick Setup](http://docs.emqtt.com/en/latest/install.html#quick-setup)
  * [/etc/init.d/emqttd](http://docs.emqtt.com/en/latest/install.html#etc-init-d-emqttd)

* **[Configuration](http://docs.emqtt.com/en/latest/config.html)**
  * [etc/vm.args](http://docs.emqtt.com/en/latest/config.html#etc-vm-args)
  * [etc/emqttd.config](http://docs.emqtt.com/en/latest/config.html#etc-emqttd-config)
  * [etc/acl.config](http://docs.emqtt.com/en/latest/config.html#etc-acl-config)
  * [etc/clients.config](http://docs.emqtt.com/en/latest/config.html#etc-clients-config)
  * [etc/rewrite.config](http://docs.emqtt.com/en/latest/config.html#etc-rewrite-config)

* **[Clustering](http://docs.emqtt.com/en/latest/cluster.html)**
  * [Distributed Erlang/OTP](http://docs.emqtt.com/en/latest/cluster.html#distributed-erlang-otp)
  * [Cluster Design](http://docs.emqtt.com/en/latest/cluster.html#cluster-design)
  * [Cluster Setup](http://docs.emqtt.com/en/latest/cluster.html#cluster-setup)
  * [Session across Nodes](http://docs.emqtt.com/en/latest/cluster.html#session-across-nodes)
  * [The Firewall](http://docs.emqtt.com/en/latest/cluster.html#the-firewall)
  * [Network Partitions](http://docs.emqtt.com/en/latest/cluster.html#network-partitions)

* **[Bridge](http://docs.emqtt.com/en/latest/bridge.html)**
  * [emqttd Bridge](http://docs.emqtt.com/en/latest/bridge.html#emqttd-bridge)
  * [mosquitto Bridge](http://docs.emqtt.com/en/latest/bridge.html#mosquitto-bridge)
  * [rsmb Bridge](http://docs.emqtt.com/en/latest/bridge.html#rsmb-bridge)

* **[User Guide](http://docs.emqtt.com/en/latest/guide.html)**
  * [Authentication](http://docs.emqtt.com/en/latest/guide.html#authentication)
  * [ACL](http://docs.emqtt.com/en/latest/guide.html#acl)
  * [MQTT Publish/Subscribe](http://docs.emqtt.com/en/latest/guide.html#mqtt-publish-subscribe)
  * [HTTP Publish API](http://docs.emqtt.com/en/latest/guide.html#http-publish-api)
  * [MQTT Over WebSocket](http://docs.emqtt.com/en/latest/guide.html#mqtt-over-websocket)
  * [$SYS Topics](http://docs.emqtt.com/en/latest/guide.html#sys-topics)
  * [Trace](http://docs.emqtt.com/en/latest/guide.html#trace)

* **[Design Guide](http://docs.emqtt.com/en/latest/design.html)**
  * [Architecture](http://docs.emqtt.com/en/latest/design.html#architecture)
  * [Connection Layer](http://docs.emqtt.com/en/latest/design.html#connection-layer)
  * [Session Layer](http://docs.emqtt.com/en/latest/design.html#session-layer)
  * [PubSub Layer](http://docs.emqtt.com/en/latest/design.html#pubsub-layer)
  * [Routing Layer](http://docs.emqtt.com/en/latest/design.html#routing-layer)
  * [Authentication and ACL](http://docs.emqtt.com/en/latest/design.html#authentication-and-acl)
  * [Hooks Design](http://docs.emqtt.com/en/latest/design.html#hooks-design)
  * [Plugin Design](http://docs.emqtt.com/en/latest/design.html#plugin-design)

* **[Commands](http://docs.emqtt.com/en/latest/commands.html)**
  * [status](http://docs.emqtt.com/en/latest/commands.html#status)
  * [broker](http://docs.emqtt.com/en/latest/commands.html#broker)
  * [cluster](http://docs.emqtt.com/en/latest/commands.html#cluster)
  * [clients](http://docs.emqtt.com/en/latest/commands.html#clients)
  * [sessions](http://docs.emqtt.com/en/latest/commands.html#sessions)
  * [routes](http://docs.emqtt.com/en/latest/commands.html#routes)
  * [topics](http://docs.emqtt.com/en/latest/commands.html#topics)
  * [subscriptions](http://docs.emqtt.com/en/latest/commands.html#subscriptions)
  * [plugins](http://docs.emqtt.com/en/latest/commands.html#plugins)
  * [bridges](http://docs.emqtt.com/en/latest/commands.html#bridges)
  * [vm](http://docs.emqtt.com/en/latest/commands.html#vm)
  * [trace](http://docs.emqtt.com/en/latest/commands.html#trace)
  * [listeners](http://docs.emqtt.com/en/latest/commands.html#listeners)
  * [mnesia](http://docs.emqtt.com/en/latest/commands.html#mnesia)

* **[Plugins](http://docs.emqtt.com/en/latest/plugins.html)**
  * [emqttd_plugin_template - Template Plugin](http://docs.emqtt.com/en/latest/plugins.html#emqttd-plugin-template-template-plugin)
  * [emqttd_dashboard - Dashboard Plugin](http://docs.emqtt.com/en/latest/plugins.html#emqttd-dashboard-dashboard-plugin)
  * [emqttd_plugin_mysql - MySQL Auth/ACL Plugin](http://docs.emqtt.com/en/latest/plugins.html#emqttd-plugin-mysql-mysql-auth-acl-plugin)
  * [emqttd_plugin_pgsql - PostgreSQL Auth/ACL Plugin](http://docs.emqtt.com/en/latest/plugins.html#emqttd-plugin-pgsql-postgresql-auth-acl-plugin)
  * [emqttd_plugin_redis - Redis Auth/ACL Plugin](http://docs.emqtt.com/en/latest/plugins.html#emqttd-plugin-redis-redis-auth-acl-plugin)
  * [emqttd_stomp - STOMP Protocol](http://docs.emqtt.com/en/latest/plugins.html#emqttd-stomp-stomp-protocol)
  * [emqttd_sockjs - STOMP/SockJS Plugin](http://docs.emqtt.com/en/latest/plugins.html#emqttd-sockjs-stomp-sockjs-plugin)
  * [emqttd_recon - Recon Plugin](http://docs.emqtt.com/en/latest/plugins.html#emqttd-recon-recon-plugin)
  * [Plugin Development Guide](http://docs.emqtt.com/en/latest/plugins.html#plugin-development-guide)

* **[Tuning Guide](http://docs.emqtt.com/en/latest/tune.html)**
  * [Linux Kernel Tuning](http://docs.emqtt.com/en/latest/tune.html#linux-kernel-tuning)
  * [Network Tuning](http://docs.emqtt.com/en/latest/tune.html#network-tuning)
  * [Erlang VM Tuning](http://docs.emqtt.com/en/latest/tune.html#erlang-vm-tuning)
  * [emqttd Broker](http://docs.emqtt.com/en/latest/tune.html#emqttd-broker)
  * [Client Machine](http://docs.emqtt.com/en/latest/tune.html#client-machine)
  * [emqtt_benchmark](http://docs.emqtt.com/en/latest/tune.html#emqtt-benchmark)

## Benchmark

* [benchmark for 0.13.0 release](benchmark-for-0.13.0-release)
* [benchmark for 0.12.0 release](benchmark-for-0.12.0-release)
* [benchmark for 0.10.4 release](benchmark-for-0.10.4-release)