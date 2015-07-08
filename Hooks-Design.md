## Overview 

emqttd supported a simple hooks mechanism in 0.8.0 release to extend the broker.

## API

emqttd_broker Hook API:

```
-export([hook/3, unhook/2, foreach_hooks/2, foldl_hooks/3]).
```

### Hook 

``` 
-spec hook(Hook :: atom(), Name :: any(), MFA :: mfa()) -> ok | {error, any()}.
hook(Hook, Name, MFA) ->
    ...
```

### Unhook

```
-spec unhook(Hook :: atom(), Name :: any()) -> ok | {error, any()}.
unhook(Hook, Name) ->
    ...
```

### Foreach Hooks

```
-spec foreach_hooks(Hook :: atom(), Args :: list()) -> any().
foreach_hooks(Hook, Args) ->
    ...
```

### Foldl Hooks

```
-spec foldl_hooks(Hook :: atom(), Args :: list(), Acc0 :: any()) -> any().
foldl_hooks(Hook, Args, Acc0) ->
    ...
```

## Hooks 

Name             | Type      | Description
---------------  | ----------| --------------
client_connected | foreach   | Run when client connected successfully
client_subscribe | foldl     | Run when client subscribe topics
client_unsubscribe | foldl   | Run when client unsubscribe topics
client_publish   | foldl     | Run when client publish message
client_disconnected | foreach | Run when client disconnnected

## Limit

The design is experimental.

TODO: 0.9.0 Hooks

Hooks in 0.9.0:

1. client.connected
2. client.disconnected
3. client.subscribe
4. client.unsubscribe
5. message.publish
6. message.acked

.....

