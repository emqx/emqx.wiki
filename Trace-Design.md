## Overview

emqttd could trace packets received/sent by specific clientid or topic, and write trace log into file.

## Trace Commands

### Trace clientid

```
./bin/emqttd_ctl trace client "clientid" "trace_clientid.log"
```

### Trace topic

```
./bin/emqttd_ctl trace topic "topic" "trace_topic.log"
```

### Stop Trace

```
./bin/emqttd_ctl trace client "clientid" off
./bin/emqttd_ctl trace topic "topic" off
```

### Lookup Traces

```
./bin/emqttd_ctl trace list
```

## Trace API

Trace api is defined in emqttd_trace.erl module:

```
-type trace_who() :: {client | topic, binary()}.

-spec start_trace(trace_who(), string()) -> ok | {error, any()}.
start_trace({client, ClientId}, LogFile) ->
    ......
start_trace({topic, Topic}, LogFile) ->
    ......

-spec stop_trace(trace_who()) -> ok | {error, any()}.
stop_trace({client, ClientId}) ->
    ......
stop_trace({topic, Topic}) ->
    ......
```