
## Events

emqttd_event:notify({connectd, ClientId})

emqttd_event:notify({disconnectd, ClientId, Reason})

emqttd_event:notify({subscribed, ClientId, [Topic]})

emqttd_event:notify({unsubscribed, ClientId, [Topic]})

 
## SYS Topics

$SYS/brokers/emqttd@127.0.0.1/clients/akakakkadkdk/connected

$SYS/brokers/emqttd@127.0.0.1/clients/akakakkadkdk/disconnected



