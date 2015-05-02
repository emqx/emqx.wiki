## PubSub Sequence

### Clean Session = 1

```

title PubSub Sequence(Clean Session = 1)

ClientA-->PubSub: Publish Message
PubSub-->ClientB: Dispatch Message
```

![PubSub_CleanSess_1](http://emqtt.io/static/img/design/PubSub_CleanSess_1.png)

### Clean Session = 0

```
title PubSub Sequence(Clean Session = 0)

ClientA-->SessionA: Publish Message
SessionA-->PubSub: Publish Message
PubSub-->SessionB: Dispatch Message
SessionB-->ClientB: Dispatch Message

```
![PubSub_CleanSess_0](http://emqtt.io/static/img/design/PubSub_CleanSess_0.png)


## Qos

PubQos | SubQos | In Message | Out Message
-------|--------|------------|-------------
   0   |   0    |   0        | 0
   0   |   1    |   0        | 0
   0   |   2    |   0        | 0
   1   |   0    |   1        | 0
   1   |   1    |   1        | 1
   1   |   2    |   1        | 1
   2   |   0    |   2        | 0
   2   |   1    |   2        | 1
   2   |   2    |   2        | 2


## Topic Functions Benchmark

Mac Air(11):

Function     | Time(microseconds)
-------------|--------------------
match        | 6.25086
triples      | 13.86881
words        | 3.41177
binary:split | 3.03776

iMac:

Function     | Time(microseconds)
-------------|--------------------
match        | 3.2348
triples      | 6.93524
words        | 1.89616
binary:split | 1.65243
