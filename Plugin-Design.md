## Overview

A plugin is just an erlang application that extends emqttd broker functions.

## Usage

## Commands

./bin/emqttd_ctl plugins list

./bin/emqttd_ctl plugin load emqttd_plugin_demo

./bin/emqttd_ctl plugin unload emqttd_plugin_demo


## etc/plugins.config

All loaded plugins configured in this file. For example:

```
[
 {emqttd_plugin_demo, [
    {config, value}
 ]},
 {emqttd_dashboard, [
    {listener,
        {http, 8080, [
            {acceptors, 4},
            {max_clients, 512}]}}
 ]}
].     
```

## API

emqttd_plugin_manager.erl


## Process

emqttd_plugin_manager:load_all_plugins() after emqttd application started...

emqttd_plugin_manager:unload_all_plugins() before emqttd application stopped?


