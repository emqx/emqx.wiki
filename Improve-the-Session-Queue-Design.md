## etc/emqttd.config

```
        %% Session
        {session, [
            %% Expired after 2 days
            {expired_after, 48},

            %% Max number of QoS 1 and 2 messages that can be “in flight” at one time.
            %% 0 means no limit
            {max_inflight, 100},

            %% Max retries for unack Qos1/2 messages
            {unack_retries, 3},

            %% Retry after 4, 8, 16 seconds
            {unack_timeout, 4},

            %% Awaiting PUBREL Timeout
            {await_rel_timeout, 8},

            %% Max Packets that Awaiting PUBREL, 0 means no limit
            {max_awaiting_rel, 0}

        ]},
        %% Session
        {queue, [
            %% Max queue length. enqueued messages when persistent client disconnected,
            %% or inflight window is full.
            {max_length, 1000},

            %% Low-water mark of queued messsages
            {low_watermark, 0.2},

            %% High-water mark of queued messsages
            {high_watermark, 0.6},

            %% Queue Qos0 messages?
            {queue_qos0, true}
        ]}
```