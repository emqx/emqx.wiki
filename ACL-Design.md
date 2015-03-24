## Overview

An implementation may restrict access to Server resources based on information provided by the Client such as User Name, Client Identifier, the hostname/IP address of the Client, or the outcome of authentication mechanisms.
  
## MQTT User

A MQTT User identified by Peername, ClientId and Username.

## Access Rule

### Pattern

allow | deny Who subscribe | publish Topic

Who         :: all | ClientId | {client, ClientId} | {peername, IpAddr} | {username, Username}

ClientId    :: string() | {regexp, RegExp}

IpAddr      :: string() | inet:ip_address()

Username    :: string() | {regexp, RegExp}

RegExp      :: string()

Topic       :: all | string()

### Examples

```
allow {clientid, {regexp, "^client_*"}} subscribe "anna"
deny  {clientid, "xxxx"} publish "#"
allow {clientid, "abcd"} publish "#"
allow {peername, "127.0.0.1"} subscribe "$SYS/#"
allow {peername, "127.0.0.1"} subscribe all
allow {clientid, "clientid"} subscribe  "#"
allow {clientid, {regexp, "abcd"}} publish "anna"
allow all subscribe all
deny  all subscribe all
allow all
deny all
```

## Access API

Defined in emqttd_acl.erl:

```
-spec check(PubSub :: publish | subscribe, MqttUser :: mqtt_user(), Topic :: binary()) -> ok | refused.
emqttd_acl:check(PubSub, MqttUser, Topic).

-spec allow(PubSub :: subscribe | publish, MqttUser :: mqtt_user(), Topic :: binary()) -> ok | refused.
emqttd_acl:allow(PubSub, From, Topic)

-spec deny(PubSub :: subscribe | publish, MqttUser :: mqtt_user(), Topic :: binary()) -> ok | refused.
emqttd_acl:deny(PubSub, From, Topic)

```