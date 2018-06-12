The Presto API is pretty much undocumented, but it has a few vaguely useful endpoints.

URL | Info
------------|-----------------------------------
http://presto.vertigo.stitchfix.com:8889/v1/cluster | Same info as the cluster overview in the UI
http://presto.vertigo.stitchfix.com:8889/v1/info
http://presto.vertigo.stitchfix.com:8889/v1/info/state | ACTIVE or SHUTTING_DOWN
http://presto.vertigo.stitchfix.com:8889/v1/node | Seems to be heartbeat stats.
http://presto.vertigo.stitchfix.com:8889/v1/node/failed | Seems to be heartbeat failures.
http://presto.vertigo.stitchfix.com:8889/v1/query | (large result)
http://presto.vertigo.stitchfix.com:8889/v1/task | (large result)

Source code lives at https://github.com/stitchfix/presto/tree/master/presto-main/src/main/java/com/facebook/presto/server



