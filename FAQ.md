
Q1. the port 4369 and another random port is secure?

```
HI, when start emqttd , I found the port 4369 and another random port(63703) is open, are this security ?

Example: 
tcp 0 0 0.0.0.0:4369 0.0.0.0:* LISTEN 13736/epmd
tcp 0 0 0.0.0.0:8083 0.0.0.0:* LISTEN 16745/beam.smp
tcp 0 0 0.0.0.0:8883 0.0.0.0:* LISTEN 16745/beam.smp
tcp 0 0 0.0.0.0:63703 0.0.0.0:* LISTEN 16745/beam.smp
tcp 0 0 0.0.0.0:1883 0.0.0.0:* LISTEN 16745/beam.smp

1883: mqtt no ssl
8883: mqtt with ssl
8083: websocket
```

4369 and some random ports are opened by erlang node for internal communication. Configure your firewall to allow 1883, 8883, 8083 ports to be accessed from outside for security.

Access control of emqttd broker has two layers:

eSockd TCP Acceptor, Ipaddress based Access Control, Example:

```
  {access, [{deny, "192.168.1.1"},
            {allow, "192.168.1.0/24"},
            {deny, all}]}
```

MQTT Subscribe/Publish Access Control by etc/acl.config, Example:

```
{allow, {ipaddr, "127.0.0.1"}, pubsub, ["$SYS/#", "#"]}.

{deny, all, subscribe, ["$SYS/#", {eq, "#"}]}.

{allow, all}.
```

Q2. cannot compile emqttd under Chinese folder?

It seems that rebar cannot support Chinese folder name.

Q3. emqttd is ready for production ? 

The core functions are solid and scalable. A small full-time team with many contributors are developing this project. You could submit issues if any feature requests or bug reports.

Q4. Benchmark and performance issue

Wiki: https://github.com/emqtt/emqttd/wiki/One-Million-Connections
