## Overview

**Notice that 0.10.0 release with a new plugin architecture.**

A plugin is just an erlang application that extends emqttd broker.

The plugin application should be in "emqttd/plugins/" folder to build. 


## Plugin Project

You could create a standalone plugin project outside emqttd, and then add it to "emqttd/plugins/" folder by "git submodule". 

Git submodule to compile emqttd_dashboard plugin with the broker, For example:

```
git submodule add https://github.com/emqtt/emqttd_dashboard.git plugins/emqttd_dashboard
make
```

## plugin.config

**Each plugin should have a 'etc/plugin.config' file**

For example, project structure of emqttd_dashboard plugin:

```
 LICENSE
 README.md
 ebin
 etc
 priv
 src
```

etc/plugin.config for emqttd_dashboard plugin:

```
[
  {emqttd_dashboard, [
    {listener,
        {emqttd_dashboard, 18083, [
            {acceptors, 4},
            {max_clients, 512}]}}
  ]}
].
```

## Build emqttd with plugins

Put all the plugins you required to 'plugins/' folder of emqttd project, and then:

```
make
make dist
```

## Load Plugin

Use './bin/emqttd_ctl' to load/unload plugin, when emqttd broker started.

```
./bin/emqttd_ctl plugins load emqttd_plugin_demo

./bin/emqttd_ctl plugins unload emqttd_plugin_demo
```

## Query Plugins

'./bin/emqttd_ctl plugins list' to query all plugins.

## API

```
%% Load all active plugins after broker started
emqttd_plugins:load() 

%% Load new plugin
emqttd_plugins:load(Name)

%% Unload all active plugins before broker stopped
emqttd_plugins:unload()

%% Unload a plugin
emqttd_plugins:load(Name)
```

