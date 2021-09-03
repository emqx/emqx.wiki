# **Welcome to the Erlang MQTT Broker's wiki!**

emqx(Erlang MQTT Broker) is a massively scalable and clusterable MQTT V3.1/V3.1.1 broker written in Erlang/OTP.

emqx is fully open source and licensed under the Apache Version 2.0. emqx implements both MQTT V3.1、V3.1.1 and V5.0 protocol specifications, and supports WebSocket, STOMP, SockJS, CoAP and MQTT-SN at the same time.

--
![emqx](https://docs.emqx.io/static/images/logo.svg)
--

The emqx project provides a scalable, enterprise grade, extensible open-source MQTT broker for IoT, M2M, Smart Hardware, Mobile Messaging and HTML5 Web Messaging Applications.

Sensors, Mobiles, Web Browsers and Application Servers could be connected by emqx brokers with asynchronous PUBSUB MQTT messages.

## Erlang MQTT Broker's Documentation

* **[Get Started](https://docs.emqx.io/broker/v3.0/en/getstarted.html)**
  * [Overview](https://docs.emqx.io/broker/v3.0/en/getstarted.html#overview)
  * [Features](https://docs.emqx.io/broker/v3.0/en/getstarted.html#features)
  * [Quick Start](https://docs.emqx.io/broker/v3.0/en/getstarted.html#quick-start)
  * [Web Dashboard](https://docs.emqx.io/broker/v3.0/en/getstarted.html#web-dashboard)
  * [Plugins](https://docs.emqx.io/broker/v3.0/en/getstarted.html#plugins)
  * [One Million Connections](https://docs.emqx.io/broker/v3.0/en/getstarted.html#one-million-connections)
  * [MQTT Client Libraries](https://docs.emqx.io/broker/v3.0/en/getstarted.html#mqtt-client-libraries)

* **[Installation](https://docs.emqx.io/broker/v3.0/en/install.html)**
  * [Download Packages](https://docs.emqx.io/broker/v3.0/en/install.html#download-packages)
  * [Installing on Linux](https://docs.emqx.io/broker/v3.0/en/install.html#installing-on-linux)
  * [Installing on FreeBSD](https://docs.emqx.io/broker/v3.0/en/install.html#installing-on-freebsd)
  * [Installing on Mac OS X](https://docs.emqx.io/broker/v3.0/en/install.html#installing-on-mac-os-x)
  * [Installing on Windows](https://docs.emqx.io/broker/v3.0/en/install.html#installing-on-windows)
  * [Install via Docker Image](https://docs.emqx.io/broker/v3.0/en/install.html#install-via-docker-image)
  * [Installing From Source](https://docs.emqx.io/broker/v3.0/en/install.html#installing-from-source)
  * [TCP Ports Used](https://docs.emqx.io/broker/v3.0/en/install.html#tcp-ports-used)
  * [Quick Setup](https://docs.emqx.io/broker/v3.0/en/install.html#quick-setup)
  * [/etc/init.d/emqx](https://docs.emqx.io/broker/v3.0/en/install.html#etc-init-d-emqx)

* **[Configuration](https://docs.emqx.io/broker/v3.0/en/config.html)**
  * [EMQ 2.0 Config Syntax](https://docs.emqx.io/broker/v3.0/en/config.html#emq-2-0-config-syntax)
  * [OS Environment Variables](https://docs.emqx.io/broker/v3.0/en/config.html#os-environment-variables)
  * [EMQ Node and Cookie](https://docs.emqx.io/broker/v3.0/en/config.html#emq-node-and-cookie)
  * [Erlang VM Arguments](https://docs.emqx.io/broker/v3.0/en/config.html#erlang-vm-arguments)
  * [Log Level and File](https://docs.emqx.io/broker/v3.0/en/config.html#log-level-and-file)
  * [MQTT Protocol Parameters](https://docs.emqx.io/broker/v3.0/en/config.html#mqtt-protocol-parameters)
  * [Allow Anonymous and ACL File](https://docs.emqx.io/broker/v3.0/en/config.html#allow-anonymous-and-acl-file)
  * [MQTT Session Parameters](https://docs.emqx.io/broker/v3.0/en/config.html#mqtt-session-parameters)
  * [MQTT Message Queue](https://docs.emqx.io/broker/v3.0/en/config.html#mqtt-message-queue)
  * [Sys Interval of Broker](https://docs.emqx.io/broker/v3.0/en/config.html#sys-interval-of-broker)
  * [PubSub Parameters](https://docs.emqx.io/broker/v3.0/en/config.html#pubsub-parameters)
  * [MQTT Bridge Parameters](https://docs.emqx.io/broker/v3.0/en/config.html#mqtt-bridge-parameters)
  * [Plugins' Etc Folder](https://docs.emqx.io/broker/v3.0/en/config.html#plugins-etc-folder)
  * [MQTT Listeners](https://docs.emqx.io/broker/v3.0/en/config.html#mqtt-listeners)
  * [System Monitor](https://docs.emqx.io/broker/v3.0/en/config.html#system-monitor)
  * [Plugin Configuration Files](https://docs.emqx.io/broker/v3.0/en/config.html#plugin-configuration-files)

* **[Clustering](https://docs.emqx.io/broker/v3.0/en/cluster.html)**
  * [Distributed Erlang/OTP](https://docs.emqx.io/broker/v3.0/en/cluster.html#distributed-erlang-otp)
  * [Cluster Design](https://docs.emqx.io/broker/v3.0/en/cluster.html#cluster-design)
  * [Cluster Setup](https://docs.emqx.io/broker/v3.0/en/cluster.html#cluster-setup)
  * [Session across Nodes](https://docs.emqx.io/broker/v3.0/en/cluster.html#session-across-nodes)
  * [The Firewall](https://docs.emqx.io/broker/v3.0/en/cluster.html#the-firewall)
  * [Network Partitions](https://docs.emqx.io/broker/v3.0/en/cluster.html#network-partitions)
  * [Consistent Hash and DHT](https://docs.emqx.io/broker/v3.0/en/cluster.html#consistent-hash-and-dht)

* **[Bridge](https://docs.emqx.io/broker/v3.0/en/bridge.html)**
  * [EMQ Node Bridge](https://docs.emqx.io/broker/v3.0/en/bridge.html#emq-node-bridge)
  * [EMQ Bridge CLI](https://docs.emqx.io/broker/v3.0/en/bridge.html#emq-bridge-cli)
  * [mosquitto Bridge](https://docs.emqx.io/broker/v3.0/en/bridge.html#mosquitto-bridge)
  * [rsmb Bridge](https://docs.emqx.io/broker/v3.0/en/bridge.html#rsmb-bridge)

* **[User Guide](https://docs.emqx.io/broker/v3.0/en/guide.html)**
  * [Authentication](https://docs.emqx.io/broker/v3.0/en/guide.html#authentication)
  * [Allow Anonymous](https://docs.emqx.io/broker/v3.0/en/guide.html#allow-anonymous)
  * [ACL](https://docs.emqx.io/broker/v3.0/en/guide.html#acl)
  * [MQTT Publish/Subscribe](https://docs.emqx.io/broker/v3.0/en/guide.html#mqtt-publish-subscribe)
  * [HTTP Publish API](https://docs.emqx.io/broker/v3.0/en/guide.html#http-publish-api)
  * [MQTT Over WebSocket](https://docs.emqx.io/broker/v3.0/en/guide.html#mqtt-over-websocket)
  * [$SYS Topics](https://docs.emqx.io/broker/v3.0/en/guide.html#sys-topics)
  * [Trace](https://docs.emqx.io/broker/v3.0/en/guide.html#trace)

* **[Advanced](https://docs.emqx.io/broker/v3.0/en/advanced.html)**
  * [Local Subscription](https://docs.emqx.io/broker/v3.0/en/advanced.html#local-subscription)
  * [Shared Subscription](https://docs.emqx.io/broker/v3.0/en/advanced.html#shared-subscription)

* **[Design](https://docs.emqx.io/broker/v3.0/en/design.html)**
  * [Architecture](https://docs.emqx.io/broker/v3.0/en/design.html#architecture)
  * [Connection Layer](https://docs.emqx.io/broker/v3.0/en/design.html#connection-layer)
  * [Session Layer](https://docs.emqx.io/broker/v3.0/en/design.html#session-layer)
  * [PubSub Layer](https://docs.emqx.io/broker/v3.0/en/design.html#pubsub-layer)
  * [Routing Layer](https://docs.emqx.io/broker/v3.0/en/design.html#routing-layer)
  * [Authentication and ACL](https://docs.emqx.io/broker/v3.0/en/design.html#authentication-and-acl)
  * [Hooks Design](https://docs.emqx.io/broker/v3.0/en/design.html#hooks-design)
  * [Plugin Design](https://docs.emqx.io/broker/v3.0/en/design.html#plugin-design)
  * [Mnesia/ETS Tables](https://docs.emqx.io/broker/v3.0/en/design.html#mnesia-ets-tables)

* **[Commands](https://docs.emqx.io/broker/v3.0/en/commands.html)**
  * [status](https://docs.emqx.io/broker/v3.0/en/commands.html#status)
  * [broker](https://docs.emqx.io/broker/v3.0/en/commands.html#broker)
  * [cluster](https://docs.emqx.io/broker/v3.0/en/commands.html#cluster)
  * [clients](https://docs.emqx.io/broker/v3.0/en/commands.html#clients)
  * [sessions](https://docs.emqx.io/broker/v3.0/en/commands.html#sessions)
  * [routes](https://docs.emqx.io/broker/v3.0/en/commands.html#routes)
  * [topics](https://docs.emqx.io/broker/v3.0/en/commands.html#topics)
  * [subscriptions](https://docs.emqx.io/broker/v3.0/en/commands.html#subscriptions)
  * [plugins](https://docs.emqx.io/broker/v3.0/en/commands.html#plugins)
  * [bridges](https://docs.emqx.io/broker/v3.0/en/commands.html#bridges)
  * [vm](https://docs.emqx.io/broker/v3.0/en/commands.html#vm)
  * [trace](https://docs.emqx.io/broker/v3.0/en/commands.html#trace)
  * [listeners](https://docs.emqx.io/broker/v3.0/en/commands.html#listeners)
  * [mnesia](https://docs.emqx.io/broker/v3.0/en/commands.html#mnesia)
  * [admins](https://docs.emqx.io/broker/v3.0/en/commands.html#admins)

* **[Plugins](https://docs.emqx.io/broker/v3.0/en/plugins.html)**
  * [emqx_plugin_template - Template Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-plugin-template-template-plugin)
  * [emqx_auth_clientid - ClientID Auth Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-auth-clientid-clientid-auth-plugin)
  * [emqx_auth_username - Username Auth Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-auth-username-username-auth-plugin)
  * [emqx_dashboard - Dashboard Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-dashboard-dashboard-plugin)
  * [emqx_auth_ldap: LDAP Auth Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-auth-ldap-ldap-auth-plugin)
  * [emqx_auth_http - HTTP Auth/ACL Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-auth-http-http-auth-acl-plugin)
  * [emqx_auth_mysql - MySQL Auth/ACL Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-auth-mysql-mysql-auth-acl-plugin)
  * [emqx_auth_pgsql - PostgreSQL Auth/ACL Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-auth-pgsql-postgresql-auth-acl-plugin)
  * [emqx_auth_redis - Redis Auth/ACL Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-auth-redis-redis-auth-acl-plugin)
  * [emqx_auth_mongo - MongoDB Auth/ACL Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-auth-mongo-mongodb-auth-acl-plugin)
  * [emqx_mod_presence - Presence Module](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-mod-presence-presence-module)
  * [emqx_mod_retainer - Retainer Module](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-mod-retainer-retainer-module)
  * [emqx_mod_subscription - Subscription Module](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-mod-subscription-subscription-module)
  * [emqx_mod_rewrite - Topic Rewrite Module](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-mod-rewrite-topic-rewrite-module)
  * [emqx_coap: CoAP Protocol Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-coap-coap-protocol-plugin)
  * [emqx_sn: MQTT-SN Protocol](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-sn-mqtt-sn-protocol)
  * [emqx_stomp - STOMP Protocol](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-stomp-stomp-protocol)
  * [emqx_sockjs - STOMP/SockJS Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-sockjs-stomp-sockjs-plugin)
  * [emqx_recon - Recon Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-recon-recon-plugin)
  * [emqx_reloader - Reloader Plugin](https://docs.emqx.io/broker/v3.0/en/plugins.html#emq-reloader-reloader-plugin)
  * [Plugin Development Guide](https://docs.emqx.io/broker/v3.0/en/plugins.html#plugin-development-guide)

* **[Tuning Guide](https://docs.emqx.io/broker/v3.0/en/tune.html)**
  * [Linux Kernel Tuning](https://docs.emqx.io/broker/v3.0/en/tune.html#linux-kernel-tuning)
  * [Network Tuning](https://docs.emqx.io/broker/v3.0/en/tune.html#network-tuning)
  * [Erlang VM Tuning](https://docs.emqx.io/broker/v3.0/en/tune.html#erlang-vm-tuning)
  * [The EMQ Broker](https://docs.emqx.io/broker/v3.0/en/tune.html#the-emq-broker)
  * [Client Machine](https://docs.emqx.io/broker/v3.0/en/tune.html#client-machine)
  * [emqtt-bench](https://docs.emqx.io/broker/v3.0/en/tune.html#emqtt-benchmark)

## Benchmark

* [benchmark for 0.13.0 release](benchmark-for-0.13.0-release)
* [benchmark for 0.12.0 release](benchmark-for-0.12.0-release)
* [benchmark for 0.10.4 release](benchmark-for-0.10.4-release)
