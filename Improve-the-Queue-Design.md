
## etc/emqttd.config
    
```
   {queue, [
            %% Max messages queued when client is disconnected, or inflight messsages is overload
            {max_queued_messages, 100},
            %% High watermark of queued messsages
            {high_queue_watermark, 0.6},
            %% Low watermark of queued messsages,
            {low_queue_watermark, 0.2},
            %% Queue Qos0 offline messages?
            {queue_qos0_messages, false}
    ]},
```