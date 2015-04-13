## Topic Types

static: created when broker started

dynamic: created when subscribed, destroyed when unsubscribed 


## Direct or wildcard

Direct:

a/b/c/d

wildcard:

a/+/b
a/#
#

## SYS Topic

$SYS/#

## Process

### Create Topic

1. create trie subtree...
2. create topic

### Subscribe Topic

1. create topic if not existed
2. create subscriber

### Unsubscribe Topic

1. remove subscriber
2. remove topic if no subscribers
3. remove trie nodes if no topic


## Trie Tree



