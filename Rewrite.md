
## Overview

Feature request from @Hades32 : issue #121 

## Motivation

When operating a system for a longer time you will want to "refactor" your topic structure, just like any other part of your system. But when the clients cannot be update instantly (like IoT and mobile devices) this is a problem. Either you make double subscriptions and double your publications for the old and the new topic structure or you keep everything as it is and only add new stuff.

## Solution Proposal

In the world of HTTP the solution to above's problem has long been established: rewrite rules. E.g. an Apache has some regex that makes http://host.com/old/customers and changes it to http://host.com/new/sub/customers .

I'm proposing a similar feature for mqtt. The most straight forward approach I could think of would be to allow regex search and replace on a per Publish/Subscribe message base. So that the replacement could happen when a sub or pub arrives and the rest of the system always only sees the new topics.

## Design

A 'rewrite' configuration file: etc/rewrite.config, syntax like nginx rewrite rule:

```
{topic, "x/#", [
    {rewrite, "^x/y/(.+)$", "z/y/$1"},
    {rewrite, "^x/(.+)$", "y/$1"}
]}.

{topic, "y/+/z/#", [
    {rewrite, "^y/(.+)/z/(.+)$", "y/z/$2"}
]}.
```

Then enable 'rewrite' module in etc/emqttd.config:

```
    %% Modules
    {modules, [
        %% Rewrite rules
        {rewrite, [{file, "etc/rewrite.config"}]}
    ]},
```

## Limit

Rewrite is an experimental feature now.