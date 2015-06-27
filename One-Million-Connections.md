
## Overview

Linux configuration for emqttd to support one million connections.


## /etc/sysctl.conf

```
# max file descriptor
fs.file-max = 1000000

# Increase number of incoming connections
net.core.somaxconn = 65536
```

## /etc/security/limits.conf

```
*		 soft	nofile		1000000
*		 hard	nofile		1000000
```

Notice: restart server after tune the kernel parameters.

## emqttd/etc/vm.args

```
## Heartbeat management; auto-restarts VM if it dies or becomes unresponsive
## (Disabled by default..use with caution!)
##-heart
-smp true

## Enable kernel poll and a few async threads
+K true
+A 64

## max process numbers
+P 1000000

## Increase number of concurrent ports/sockets
-env ERL_MAX_PORTS 1000000

-env ERTS_MAX_PORTS 1000000

#-env ERL_MAX_ETS_TABLES 1024

## Tweak GC to run more often
-env ERL_FULLSWEEP_AFTER 1000
#
```

## emqttd/etc/emqttd.config

Tune TCP acceptor pool and number of max allowed clients:

```
    {listeners, [
        {mqtt, 1883, [
            %% Size of acceptor pool
            {acceptors, 64},
            %% Maximum number of concurrent clients
            {max_clients, 1000000},
            %% Socket Access Control
            {access, [{allow, all}]},
            %% Socket Options
            {sockopts, [
                {backlog, 1024}
                %Set buffer if hight thoughtput
                %{recbuf, 4096},
                %{sndbuf, 4096}
                %{buffer, 4096},
            ]}
        ]},
```

**Notice: Tune log level of lager, otherwise log message flood will crash the broker. **

```
 {lager, [
    {colored, true},
    {async_threshold, 1000},
    {error_logger_redirect, false},
    {crash_log, "log/emqttd_crash.log"},
    {handlers, [
        {lager_file_backend, [
            {formatter_config, [time, " ", pid, " [",severity,"] ", message, "\n"]},
            {file, "log/emqttd_error.log"},
            {level, error},
            {size, 104857600},
            {date, "$D0"},
            {count, 30}
        ]}
    ]}
 ]},

```

## reference

http://news.ycombinator.com/item?id=3028547

http://www.kegel.com/c10k.html

http://20bits.com/article/erlang-a-generalized-tcp-server
