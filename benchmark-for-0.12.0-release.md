# 0.12.0 Benchmark (2015-10-08)

Benchmark with the new [emqtt_benchmark](https://github.com/emqtt/emqtt_benchmark) tool.

## One CentOS6 Server(8 Core and 32G Memory)

### etc/vm.args:

```
## Enable kernel poll and a few async threads
+K true
+A 32

## max process numbers
+P 1000000

## Sets the maximum number of simultaneously existing ports for this system
+Q 409600

## max atom number
## +t

##-------------------------------------------------------------------------
## Env
##-------------------------------------------------------------------------

## Increase number of concurrent ports/sockets, deprecated in R17
-env ERL_MAX_PORTS 409600

-env ERTS_MAX_PORTS 409600
```

### Publish 4K msg/sec

Publish messages at the rate of 4K(msg/sec) on the server:

```
./emqtt_bench_pub -h localhost -c 40 -i 10 -I 10 -t test/%i -q 1
```

## Five Test Nodes(2 Core and 4G Memory)

Create 50K concurrent connections and subscribe a test/%i topic on each node:

```
./emqtt_bench_sub -h server -p 1883 -c 50000 -i 10 -t test/%i -q 1
```

And each node will receive 4k msg/sec. 

## Benchmark Result

```
250K Connections,
250K Topics,
250K Subscribers,
4K Qos1 Messages/Sec In,
20K Qos1 Messages/Sec Out,
8M+(bps) In, 40M+(bps) Out Traffic
```

Consumed:

About 3.6G memory and 400+ CPU:

```
1855 root      20   0 6640m 3.6g 3636 S 430.0 11.6 134:22.47 beam.smp
```

## ./bin/emqttd_ctl broker

```
sysdescr  : Erlang MQTT Broker
version   : 0.12.0
uptime    : 47 minutes, 36 seconds
datetime  : 2015-10-08 22:35:20
```

## ./bin/emqttd_ctl broker stats

```
clients/count       : 250000
clients/max         : 250040
queues/count        : 0
queues/max          : 0
sessions/count      : 0
sessions/max        : 0
subscribers/count   : 250000
subscribers/max     : 250001
topics/count        : 50034
topics/max          : 50035
```

## ./bin/emqttd_ctl listeners

```
listener on http:8083
  acceptors       : 4
  max_clients     : 64
  current_clients : 0
  shutdown_count  : []
listener on mqtts:8883
  acceptors       : 4
  max_clients     : 512
  current_clients : 0
  shutdown_count  : []
listener on mqtt:1883
  acceptors       : 64
  max_clients     : 1000000
  current_clients : 250000
  shutdown_count  : [{conn_closed,1257}]
listener on http:18083
  acceptors       : 4
  max_clients     : 512
  current_clients : 0
  shutdown_count  : []
```

## ./bin/emqttd_ctl vm

```
cpu/load1               : 6.66
cpu/load5               : 3.36
cpu/load15              : 1.42
memory/total            : 2927148320
memory/processes        : 1685007952
memory/processes_used   : 1684446592
memory/system           : 1242140368
memory/atom             : 520793
memory/atom_used        : 519016
memory/binary           : 381936664
memory/code             : 14450447
memory/ets              : 370218576
process/limit           : 1048576
process/count           : 500352
io/max_fds              : 500000
io/active_fds           : 87
```

## ./bin/emqttd_ctl recon node_stats

```
{[{process_count,500352},
  {run_queue,332},
  {error_logger_queue_len,0},
  {memory_total,2946546888},
  {memory_procs,1700159344},
  {memory_atoms,519178},
  {memory_bin,385076632},
  {memory_ets,370218584}],
 [{bytes_in,94022},
  {bytes_out,339721},
  {gc_count,1129},
  {gc_words_reclaimed,1498826},
  {reductions,2044055},
  {scheduler_usage,[{1,1.0},
                    {2,1.0},
                    {3,1.0},
                    {4,1.0},
                    {5,1.0},
                    {6,1.0},
                    {7,1.0},
                    {8,1.0}]}]}
```
