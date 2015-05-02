# eMQTT Design

## Architecture

## Process Control Packets

## Topic Tree

topic tree cluster...

## Message Route

### QoS1

### QoS2

## KeepAlive

## Will Message

## Session Management

## Retained Message

## MQTT over WebSocket

## Authentication

authentication based on clientId, username, password

auth backend: Redis, MySQL, Mnesia

## Authorization

authorization based ClientId, Username, Sub|Pub, Topic

## Cluster

## Bridge

##TODO: Route Chain...

packet, message handler chain???

## KeepAlive
## Retained
## QOS1
## QOS2

## Durable Subscriptions

Durable Sub:

Client->Queue->Router->Queue->Client

Normal Sub:

Client->Router->Client

Router to register queues

## Topic Tree
## Offline Message
## ACL
## Authentication with clientId
## SSL/TLS Socket
## $SYS/topics and Broker statistics...
## Cluster
## Bridge
