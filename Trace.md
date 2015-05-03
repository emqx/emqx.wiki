## Overview

emqttd could trace packets received/sent from/to specific client, or trace publish/subscribe to specific topic.

emqttd use lager:trace_file api and write trace log to file.


## Trace Commands

### Trace client

```
./bin/emqttd_ctl trace client "ClientId" "trace_clientid.log"
```

### Trace topic

```
./bin/emqttd_ctl trace topic "Topic" "trace_topic.log"
```

### Stop Trace

```
./bin/emqttd_ctl trace client "ClientId" off
./bin/emqttd_ctl trace topic "Topic" off
```

### Lookup Traces

```
./bin/emqttd_ctl trace list
```

## Trace API

Trace API defined in emqttd_trace.erl module:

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