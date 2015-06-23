## Overview

emqttd_alarm to publish message to '$SYS/brokers/+/alarms/${alarmId}/alert'.

## Payload(Json)


```
{
    "id":"queue_high_watermark.mosqsub/67652-iMac.loca",
    "severity":"warning",
    "title":"Queue mosqsub/67652-iMac.loca high-water mark",
    "summary":"queue len 7 > high_watermark 6",
    "ts":1435077931
}
```