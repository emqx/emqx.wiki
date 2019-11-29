# EMQ X v4.0 Roadmap

## EMQ X v4.0

+ [x] Optimizer
    - [x] Optimize internal session to improve overall performance `alpha.1`
    - [x] **epmd** is no longer started by default `alpha.1` 
    - [x] Improves the channel design(Better performance) `alpha.2` `alpha.3` `alpha.4` 
    - [x] Redesigned the internal modules to increase throughtput dramatically `beta.1` 
    - [x] Improve the **emqx_vm** module and update test cases `beta.4`
+ [x] Bug Fix
    - [x] CPU utilization is always 100 while EMQ X docker image (will continue to improve ) `alpha.1`  
    - [x] Fix the issue that HTTPS is unavailable `alpha.1` 
    - [x] Fix the issue that failure of SSL handshake could cause crash `beta.2`
    - [x] Check topic level for PUBLISH packet `beta.2`
    - [x] Fix message out-of-order issues when forwarding across clusters `beta.3`
    - [x] Fix the issue that **Management** encoded URI isn't handled correctly `beta.3`
    - [x] Fix the issue that the **emqx-delayed-publish** plugin can only start one in cluster `beta.3`
    - [x] Fix the issue that  delayed messages are published disorderly `beta.3`
    - [x] Fix the issue that messages maybe disordered when forwarding messages to remote nodes via **gen_rpc**
    - [x] Fix emqx crash caused by the crash of auth plugin
+ [ ] Feature
    - [x] Introduce the emqtt library(An Erlang MQTT Client) `alpha.1` 
    - [x] Replaces connection and session with client on **Dashboard** `alpha.3` 
    - [x] MQTT-SN 4.0 `beta.2`
    - [x] CoAP 4.0 `beta.2`
    - [x] Implement **emqtt** command line interface `beta.2`
    - [x] **Management** REST API supports IPv6 `beta.3`
    - [x] **Dashboard** supports IPv6 `beta.3`
    - [x] Support **Rule Engine** SQL: FOREACH/DO/INCASE/CASE/WHEN `3.2.5`
    - [x] Any Client that detects flapping will be banned `beta.4`
    - [x] Update **Management** banned API `beta.4`
    - [ ] Dashboard plugin enhancements、easy to use ACL `rc.1`
    - [ ] Optimize retain performance `rc.2`



##  Future releases

+ [ ] Optimizer
    - [ ] Plug-ins should not affect the operation of core modules, such as causing **emqx** crash
    - [ ] Clearer log format
    - [ ] Improve the **shared subscription** performance
    - [ ] Protocol processing and message routing module splitting to improve the scalability and stability of the system
    - [ ] More **Rule Engint** SQL syntax
    
+ [ ] Bug Fix
    
    - [ ] Fix plugin starts successfully anyway but the resource is unavailable
    
+ [ ] Feature
    
    + [ ] Better support cloud native architecture based on kubernetes, native support deployment and operation on kubernetes
    
    + [ ] HTTP API provides more information when starting plugin error
    
    + [ ] MQTT-SN supports DTLS
    
    + [ ] Supports Modbus TCP、LoRaWAN and OPC UA
    
    + [ ] Add plug-in implementation statistics
    
    + [ ] Adding ACL rule using REST API like **emqx-auth-clientid**
    
    + [ ] Update to OTP-22 to supports TLS 1.3
    
    + [ ] Message Statistics and rate limit base on specific topics or client
    
    + [ ]  LwM2M server plugin supports IPv6
    
    + [ ] Provide a tool through **Dashboard** to help users set ACL and authentication in the database
    
    + [ ] **emqx-auth-http** supports JSON request body
    
    + [ ] More system topics, for example: `$sys/broker/load/messages/sent/+`, the `+` can be 1min, 5min, 15min, refer to mosquito
    
    + [ ] **emqx-auth-redis** supports cluster mode
    
    + [ ] Support track on dashboard
    
    + [ ] Integration scheme of **emqx edge** and [Kuiper](https://github.com/emqx/kuiper)
    
        